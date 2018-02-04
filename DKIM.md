DKIM is an Internet Standard that enables a person or organisation to associate a domain name with an email message. This, in effect, serves as a method of claiming responsibility for a message. At its core, DKIM is powered by asymmetric cryptography. The sender's Mail Transfer Agent (MTA) signs every outgoing message with a private key. The recipient retrieves the public key from the sender's DNS records and verifies if the message body and some of the header fields were not altered since the message signing took place.

1. Install OpenDKIM + Tools:
   ```shell
   apt install opendkim opendkim-tools
   ```

2. Generate DKIM key:
   ```shell
   # create storage location of keys
   mkdir -p /etc/opendkim/keys/example.org
   cd /etc/opendkim/keys/example.org

   # generate the actual key
   opendkim-genkey --restrict --bits=4096 --selector=mail --domain=example.org

   # restrict private key to opendkim user/group
   chown opendkim:opendkim mail.private
   ```
