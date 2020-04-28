# OpenSSL

## Create a self-signed cert

    # Create the private key
    openssl genrsa -out my-cert.key 2048
    # Create the CSR
    openssl req -new -key my-cert.key -out my-cert.csr -subj "/CN=first-domain"
    # Create the certificate
    openssl x509 -req -days 365 -in my-cert.csr -signkey my-cert.key -out my-cert.crt



## Get certificate from SSL port 
    
    openssl s_client -connect mysite.com:443 -showcerts

## Test Connection to SSL port

    openssl s_client -connect mysite.com:443 -state

## Export from Java keystore to OpenSSL format 

    keytool -importkeystore 
      -srckeystore mystore.jks -destkeystore mystore.p12 \
      -srcstoretype JKS \
      -deststoretype PKCS12 \
      -srcstorepass mysecret \
      -deststorepass mysecret \
      -srcalias myalias \
      -destalias myalias \
      -srckeypass mykeypass \
      -destkeypass mykeypass \
      -noprompt
    openssl pkcs12 -in mystore.p12 -out mystore.pem -passin pass:mysecret -passout pass:mysecret
    openssl pkcs12 -in mystore.p12 -out mystore.pem -passin pass:mysecret -nodes

## Import a trusted CA into Ubuntu

    mkdir /usr/local/share/ca-certificates/self/
    cp self.crt /usr/local/share/ca-certificates/self/
    chmod 755 /usr/local/share/ca-certificates/self/
    chmod 644 /usr/local/share/ca-certificates/self/self.crt
    update-ca-certificates