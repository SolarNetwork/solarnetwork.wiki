If you'd like to obtain the necessary X.509 certificate to post data to SolarNetwork without using the SolarNode setup web console, this guide will show you how you obtain the certificate manually.

# Create a SolarNode invitation code

First you must invite a new node to your SolarNetwork account.

 1. [Sign in to SolarNetwork](https://data.solarnetwork.net/solaruser/login.do). Create a new account if you don't already have one (a link to register is available from the login page).
 2. Go to the **My Nodes** link.
 3. Click the **Invite New SolarNode** button, and follow the prompts to generate an invitation code.
 
You'll finally end up on a screen that shows you your invitation code. The code is actually just Base64 encoded compressed XML data, which you can decode like this (assuming a Unix-like environment):

	echo '<code here>' |openssl enc -base64 -d |gunzip -c
		
That should produce an XML document like this:

```xml
<NetworkAssociationDetails
   confirmationKey="7fc63f44508bbc909cf34a1808681b8bdf3e29c3a7ae3618b66364e08d8f1f7e"
   expiration="2014-03-11T04:16:04.403Z" 
   forceTLS="true" 
   host="in.solarnetwork.net" 
   identityKey="..."
   port="11444" 
   username="your@email"/>
```

# Obtain the SolarNetwork CA certificate

The SolarNetwork service acts as its own [Certification Authority](http://en.wikipedia.org/wiki/Certificate_authority) and as such tools that access it must be told to _trust_ its X.509 certificate. You must save this certificate to a file so you can use it later on. An easy way to do this is to use `openssl`:

	openssl s_client -showcerts -connect in.solarnetwork.net:11444 </dev/null 2>/dev/null \
		| openssl x509 -out SolarNetworkRootCA.crt
		
This will save the certificate to a file named **SolarNetworkRootCA.crt**. Alternatively you can use a web browser, such as Firefox, to connect to `https://in.solarnetwork.net:11444` and save the certificate to a file. Note that browsers will present a warning about the connection being _untrusted_ because it is not signed by a recognized CA.

# Confirm SolarNode association and obtain node ID

Post the **confirmationKey** and **username** parameters to `https://in.solarnetwork.net:11444/solaruser/associate.xml` as the `key` and `username` parameters. You'll need to supply the **SolarNetworkRootCA.crt** file you saved earlier:

	curl —cacert SolarNetworkRootCA.crt -X POST \
		-d 'key= 7fc63f44508bbc909cf34a1808681b8bdf3e29c3a7ae3618b66364e08d8f1f7e' \
		-d 'username=test@localhost' \
		https://in.solarnetwork.net:11444/solaruser/associate.xml
		
**Note** if the command fails with an error like _curl: (60) SSL certificate problem: Invalid certificate chain_ you can add the `-k` flag to the command to allow curl to process the request anyway.

That will return an XML document that contains your new node's assigned ID as well as the required X.509 subject name, for example:

```xml
<NetworkAssociationDetails
  confirmationKey="c355626955286116023209ccb852232447c35af235ff9c13d48e2a0cbba64fd6" 
  forceTLS="false" 
  networkCertificateStatus="Requested" 
  networkCertificateSubjectDN="UID= 16,O=SolarNetwork" 
  networkId="16"/>
```

Note but the **networkCertificateSubjectDN** and **networkId** attributes in the XML. The **networkId** is your assigned node's ID.

# Create private key and a CSR

Now you must create a private key file and then an associated Certificate Signing Request, or CSR. Again we can use `openssl`:

	openssl genrsa -out mynode.key 2048
	
This generates a new private key in the file **mynode.key**. You must keep this key safe, i.e. create a backup of this somewhere!
	
Now generate the CSR. **Note** the `-subj` value is a _reverse_ ordered version of the **networkCertificateSubjectDN** attribute returned earlier, but delimited with forward slash characters:

	openssl req -new -key mynode.key -out mynode.csr -subj '/O=SolarNetwork/UID=16' -days 3650
	
This generates the CSR in the file **mynode.csr**.

# Email the CSR to SolarNetwork

Your CSR must be approved by SolarNetwork. Once approved, the signed X.509 certificate will be emailed to you. Save the certificate to a file, e.g. **mynode.crt**.

# Start posting data!

Now you are ready to post data to SolarNetwork. You will need to provide your node's X.509 in every request. Here's an example of posting some consumption data using `curl`:

	curl --cacert SolarNetworkRootCA.crt --key mynode.key --cert mynode.crt -X POST \
	  -H 'Content-Type: text/xml;charset=UTF-8' 
	  --data '<bulkDatumUpload><ConsumptionDatum sourceId="Main" locationId="2502287" amps="1.0" volts="240.0" created="2014-03-05 13:20:30.003+1300"/></bulkDatumUpload>' \
	  https://in.solarnetwork.net:11444/solarin/bulkCollector.do

GZIP-compressed data can be sent as well, to conserve bandwidth. Assuming you took the above XML and saved it to a gzipped file named **data.xml.gz** you could:

	curl --cacert SolarNetworkRootCA.crt --key mynode.key --cert mynode.crt -X POST \
	  -H 'Content-Type: text/xml;charset=UTF-8' \
	  -H 'Content-Encoding: gzip' \
	  --data-binary @upload.xml.gz  \
	  https://in.solarnetwork.net:11444/solarin/bulkCollector.do

# Manually associate SolarNode

If you later decide you'd like to run the SolarNode application, you'll have to manually import your certificate with the following steps:

 1. Convert your private key and certificate into a PKCS12 file. **Note** you will need to set a password on the PKCS12 file.
 
 		openssl pkcs12 -export -in mynode.crt -inkey mynode.key -out mynode.p12 -name node

 2. Convert the PKCS12 file into JKS file. **Note** you will need to enter the PKCS12 file password from the previous command, **and** you will need to set both a "store" password and a "key" password for the new JKS file. You **must** use the same password for both.

 		keytool -importkeystore -destkeystore mynode.jks -srckeystore mynode.p12 -srcstoretype PKCS12
 		
   You should see output like the following:
   
 		Enter destination keystore password:  
		Re-enter new password: 
		Enter source keystore password:  
		Entry for alias node successfully imported.
		Import command completed:  1 entries successfully imported, 0 entries failed or cancelled

 3. Import the SolarNetwork CA certificate into the JKS file as the **ca** alias.
 
 		keytool -import -trustcacerts -alias ca -file SolarNetworkRootCA.crt -keystore mynode.jks
 		
 	You should see output like the following (type **yes** when prompted):
 	
		Enter keystore password:  
		Owner: CN=SolarNetwork Root CA, OU=SolarNetwork Certification Authority, O=SolarNetwork
		Issuer: CN=SolarNetwork Root CA, OU=SolarNetwork Certification Authority, O=SolarNetwork
		...

		Trust this certificate? [no]:  yes
		Certificate was added to keystore

 4. Create a manual SolarNode restore archive. The archive will contain your JKS file and various settings SolarNode requires to communicate with SolarNetwork.
    
    1. Create a directory **restore-archive** to contain the archive data, with two subdirectories named **net.solarnetwork.node.settings.ca.CASettingsService** and **net.solarnetwork.node.setup.impl.DefaultKeystoreService**.
    
    		mkdir restore-archive
    		mkdir restore-archive/net.solarnetwork.node.settings.ca.CASettingsService
    		mkdir restore-archive/net.solarnetwork.node.setup.impl.DefaultKeystoreService
    		
    2. Copy your JKS file to **restore-archive/net.solarnetwork.node.setup.impl.DefaultKeystoreService/node.jks**.
    
    		cp mynode.jks restore-archive/net.solarnetwork.node.setup.impl.DefaultKeystoreService/node.jks
    
    3. Create a CSV text file named **restore-archive/net.solarnetwork.node.settings.ca.CASettingsService/settings.csv** with the following content, replacing things in `<>` with your details, and all records can use any date for the **modeified** column:
    
			key,type,value,flags,modified
			solarnode.id,solarnode.setup,<nodeId>,0,2013-03-16 12:00:00
			solarnode.keystore.pw,solarnode.setup,"<JKS password>",0,2013-03-16 12:00:00
			solarnode.solarnet.confirmation,solarnode.setup,<confirmationKey>,0,2013-03-16 12:00:00
			solarnode.solarnet.forceTLS,solarnode.setup,true,0,2013-03-16 12:00:00
			solarnode.solarnet.host,solarnode.setup,in.solarnetwork.net,0,2013-03-16 12:00:00
			solarnode.solarnet.port,solarnode.setup,11444,0,2013-03-16 12:00:00
   
    4. Zip up the directories **under** `restore-archive`. Don't include the `restore-archive` directory in your zip archive:
    
    		cd restore-archive
			zip -r ../mynode-restore-archive.zip *
			adding: net.solarnetwork.node.settings.ca.CASettingsService/ (stored 0%)
			adding: net.solarnetwork.node.settings.ca.CASettingsService/settings.csv (deflated 49%)
			adding: net.solarnetwork.node.setup.impl.DefaultKeystoreService/ (stored 0%)
			adding: net.solarnetwork.node.setup.impl.DefaultKeystoreService/node.jks (deflated 12%)

 5. Upload **mynode-restore-archive.zip** to your node's setup screen (<http://mynode:8080/setup/associate/restore>). When the restore completes, you should see a successful message, and must now restart the SolarNode service for the changes to take effect. Once SolarNode has been restarted, you can navigate to the normal setup screen <http://mynode:8080/setup>. Your certificate should appear in the **Certificates** screen.
