1. Make the following changes in httpd.conf:

`# To enable compression for json files only`
`<Directory "/Library/WebServer/Documents">`
    `# Add this line`
    `AddOutputFilterByType DEFLATE application/json`
`</Directory>`

`# To use pre-compressed file`
`<IfModule mime_module>`

    `# Uncommented this line`
    `AddEncoding x-gzip .gz .tgz`

    `# Commented this line`
    `#AddType application/x-gzip .gz .tgz`

`</IfModule>`

2. Test and restart apache

`sudo apachectl -t (test configuration)`
`sudo apachectl restart `

3. Create compressed copy of json file

`gzip -c BarrierAndStreamInfoOptNetworkReduced2.json > BarrierAndStreamInfoOptNetworkReduced2.json.gz`
