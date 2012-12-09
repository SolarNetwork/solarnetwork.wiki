# SolarNetwork Developer PKI Guide

This page describes how to set up PKI support when developing SolarNode <-> SolarNet secure communication.
This guide assumes you have your [Eclipse development environment][eclipse-setup] set up as well as
the [SolarNode][node-setup] and [SolarNet][central-setup] environments.

## Configure development settings

You need to configure some development settings in the **/solarnetwork-osgi-target/configurations/services** directory:

### net.solarnetwork.central.in.cfg

Configure the host as **localhost** and the port that matches how you've configured your local Tomcat server (see the **/solarnetwork-osgi-target/config/tomcat-server.xml** file). For example:

	SimpleNetworkIdentityBiz.host = localhost
	SimpleNetworkIdentityBiz.port = 8080

### net.solarnetwork.central.user.biz.cfg

Configure a development certificate subject DN template that matches the PKI infrastructure you want to set up. This DN must be consistent with the CA you'll be using to sign the certificates with. For example:

	RegistrationBiz.networkCertificateSubjectDNFormat = UID=%s,O=SolarDev

### net.solarnetwork.node.setup.cfg

Configure a simple manual password for the node's key store. This will simplify configuring TLS in Tomcat. For example:

	PKIService.manualKeyStorePassword = dev123

## Set up Certification Authority (CA)

Now you must sign the node's CSR. To do this, you must create a Certification Authority that will act as the trusted root for the SolarNetwork platform. OpenSSL can do this for you, and there are [lots of][google-ca-openssl] references such as [this][openssl-pki-1] or [that][openssl-pki-2] to help you create the CA self-signed certificate and then sign the CSR the node created.

For example, here is how you can set up a CA `CN=Developer CA, O=SolarDev`:

	mkdir -m 0700 CA CA/certs CA/crl CA/newcerts CA/private
	openssl genrsa -des3 -out CA/private/ca.key 4096
	openssl req -new -x509 -extensions v3_ca -key CA/private/ca.key -out CA/certs/ca.crt \
		-days 3650 -subj '/CN=Developer CA/O=SolarDev/'
	touch CA/index.txt
	echo '01' >> CA/serial
	
Now create a policy file for the CA, named **policy.cfg** with the following contents:

	[ ca ]
	default_ca      = CA_solardev

	[ CA_solardev ]

	dir            = ./CA
	database       = $dir/index.txt
	new_certs_dir  = $dir/newcerts

	certificate    = $dir/certs/ca.crt
	serial         = $dir/serial
	private_key    = $dir/private/ca.key
	RANDFILE       = $dir/private/.rand

	default_days   = 3650
	default_crl_days= 30
	default_md     = md5

	policy         = policy_solardevweb
	email_in_dn    = no                    # Don't add the email into cert DN

	name_opt       = ca_default            # Subject name display option
	cert_opt       = ca_default            # Certificate display option
	copy_extensions = none                 # Don't copy extensions from request

	[ policy_solardevweb ]
	organizationName       = supplied
	commonName             = supplied

	[ policy_solardevnode ]
	organizationName       = supplied
	userId            	   = supplied

## Associate a new node

Start up the SolarNetwork OSGi platform in Eclipse, and then use the SolarNet registration app (/solarreg) to register yourself as a new SolarNet user. You can use the **net.solarnetwork.central.common.mail.mock** bundle to have the user registration code logged to the console rather than relying on an actual email to be sent. Once registered, invite a new SolarNode (under the **My Nodes** section). Copy the invitation code, then go to the SolarNode setup app (/setup). Paste in the invitation and complete the association process.

At this point, you'll have assigned the node an ID and generated a CSR for the node's certificate. Save this to a file, for example **1012.csr**. Here I'm using the assigned node ID _1012_ but your node ID will probably be different.

## Sign the node's CSR

	openssl ca -in 1012.csr -out CA/certs/1012.crt \
		-config policy.cfg -policy policy_solardevnode

Then create a PKCS#7 chain file to import into the SolarNode app:

	openssl crl2pkcs7 -nocrl -certfile CA.crt -certfile node.crt  -out 1012-chain.p7p

Now use the **Certificates** section on the SolarNode app to import the certificate chain you created.

## Generate Development webserver certificate

The SolarNet server will need a server TLS certificate now to complete the secure connection to the SolarNode. First you must generate a new private key and CSR for the webserver, which we'll call _solarnetworkdev.net_:

	openssl req -new -nodes -newkey rsa:2048 -keyout solarnetworkdev.key \
		-out solarnetworkdev.csr -days 3650 -subj '/CN=solarnetworkdev.net/O=SolarDev/'

Now sign the webserver certificate:

	openssl ca -in solarnetworkdev.csr -out CA/certs/solarnetworkdev.crt \
		-config policy.cfg -policy policy_solardevweb 

Use OpenSSL to export the certificates as a PKCS#12 file, with the webserver certificate named *central* and the CA certificate *ca*:

	openssl pkcs12 -export -in CA/certs/solarnetworkdev.crt -inkey solarnetworkdev.key \
		-out solardev-tomcat.p12 -name central -CAfile CA/certs/ca.crt -caname ca -chain
		
It will ask you to assign a password. Use the same password you configured in the `PKIService.manualKeyStorePassword` setting, for example _dev123_. 

## Import the webserver certificate into the node's keystore

For development, we'll store the SolarNode and SolarNet certificates in the same keystore, as this simplifies the configuration. The node's keystore will be located at **/solarnetwork-osgi-target/conf/pki/node.jks** within the Eclipse workspace. Use a tool such as [Portecle](http://portecle.sourceforge.net/) to open the *node.jks* store and then import the *central* key pair from the **solardev-tomcat.p12** file you created earlier. You should end up with a keystore with 3 entries in it: _ca_, _central_, and _node_:

![](images/portecle-dev-keystore.png)



  [eclipse-setup]: Eclipse-Setup-Guide
  [node-setup]: SolarNode-Development-Guide
  [central-setup]: SolarNet-Development-Guide
  [google-ca-openssl]: http://www.google.com/search?q=certification+authority+with+openssl
  [openssl-pki-1]: http://www.octaldream.com/~scottm/talks/ssl/opensslca.html
  [openssl-pki-2]: http://www.area536.com/projects/be-your-own-certificate-authority-with-openssl/
  


