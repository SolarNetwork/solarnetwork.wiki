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

	openssl s_client -showcerts -connect in.solarnetwork.net:11444 </dev/null
		
This will output the certificate chain; the last certificate will be:

	/O=SolarNetwork/OU=SolarNetwork Certification Authority/CN=SolarNetwork Root CA
	-----BEGIN CERTIFICATE-----
	MIID7zCCAtegAwIBAgIBATANBgkqhkiG9w0BAQsFADBlMRUwEwYDVQQKEwxTb2xh
	ck5ldHdvcmsxLTArBgNVBAsTJFNvbGFyTmV0d29yayBDZXJ0aWZpY2F0aW9uIEF1
	dGhvcml0eTEdMBsGA1UEAxMUU29sYXJOZXR3b3JrIFJvb3QgQ0EwHhcNMTMwMTIw
	MDAxMDEyWhcNMjEwMTIwMDAxMDEyWjBlMRUwEwYDVQQKEwxTb2xhck5ldHdvcmsx
	LTArBgNVBAsTJFNvbGFyTmV0d29yayBDZXJ0aWZpY2F0aW9uIEF1dGhvcml0eTEd
	MBsGA1UEAxMUU29sYXJOZXR3b3JrIFJvb3QgQ0EwggEiMA0GCSqGSIb3DQEBAQUA
	A4IBDwAwggEKAoIBAQC4XWopWuuiObrsnAT5jjekpGHc+/6T+wGhvuJ536+zSkAa
	L6ZaEKtPBrmpEH0VsJd5R8v/WjsZQO0jkajWV2lv+ZB1xqgbf04UqfEE6bfBU5xP
	x1nk/ZUPDB2Ry87hyxwAVh1vz6NIBQgrXd20yfveDwEXH43u9Xt/nNqYQidhG6Fs
	TsE3mvnygWjwl6gdj7dLL078Dn55naQ0VpaTmy+26uAUPK6YV2WippfdCAO3j6X0
	gCEvG/vT9bbZ9HP03znJeofgMbj+ySzAkbGTzWhD0szdUXqXITkWvCH3c8AepCll
	2ZOC5eblDyQ5fVIAYSUafzzBj6+6tYNDitcdHVCfAgMBAAGjgakwgaYwHwYDVR0j
	BBgwFoAUQONYy4tIvomXxbFIwOLrlfjOmCUwDwYDVR0TAQH/BAUwAwEB/zAOBgNV
	HQ8BAf8EBAMCAcYwHQYDVR0OBBYEFEDjWMuLSL6Jl8WxSMDi65X4zpglMEMGCCsG
	AQUFBwEBBDcwNTAzBggrBgEFBQcwAYYnaHR0cDovL2NhLnNvbGFybmV0d29yay5u
	ZXQ6ODA4MC9jYS9vY3NwMA0GCSqGSIb3DQEBCwUAA4IBAQCDYl5b5NFQ4ut7WZqG
	99aLfigP6zHaLp+ltWGBdXacH/jYZRJedsjxLDGOx2UGinbW7ZOTCyuFRBBIAdsS
	KH/84l3KwEM7rK3CODOoeBsA4AlNIaY49NKbETvBDnJOsGfbCaU1fHly7A/G/f0U
	Ftbicaz8MpWWn1LCeJtxQeREnwkHtcToTKlCGAH8SsaAvQ/QoO9EUP/b+IObjQCo
	tVGQBzqOBvefm4GDV2BZY5Zj1QuKZcfy2OSviCGxy4aXsQO0tNo/pgklY0DIc6XK
	Q4GIctOWR07MnGeNzeyogRxfweSy7po7mHb23qK4wJ9tWMKlmdJnrKGHGf+Pazoj
	glzU
	-----END CERTIFICATE-----

Save that text to a file named **SolarNetworkRootCA.crt**. Alternatively you can use a web browser, such as Firefox, to connect to `https://in.solarnetwork.net:11444` and save the certificate to a file. Note that browsers will present a warning about the connection being _untrusted_ because it is not signed by a recognized CA.

# Confirm SolarNode association and obtain node ID

Post the **confirmationKey** and **username** parameters to `https://in.solarnetwork.net:11444/solaruser/associate.xml` as the `key` and `username` parameters. You'll need to supply the **SolarNetworkRootCA.crt** file you saved earlier:

	curl —cacert SolarNetworkRootCA.crt -X POST \
		-d 'key= 7fc63f44508bbc909cf34a1808681b8bdf3e29c3a7ae3618b66364e08d8f1f7e' \
		-d 'username=test@localhost' \
		https://in.solarnetwork.net:11444/solaruser/associate.xml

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

# Email the CSR to SolarNetwork.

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
