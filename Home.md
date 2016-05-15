* git clone https://github.com/muchlearning/cert-chain-resolver-py.git
* cert-chain-resolver.py -i www.site.com.pem -o www.site.com.ca.pem
* https://knowledge.geotrust.com/support/knowledge-base/index?page=content&id=SO9557&actp=LIST

# Redirects
* http://serverfault.com/questions/700812/view-the-ssl-certificate-of-a-page-that-immediately-redirects-to-another
* openssl s_client -connect foo.example.com:443 < /dev/null | openssl x509 -text