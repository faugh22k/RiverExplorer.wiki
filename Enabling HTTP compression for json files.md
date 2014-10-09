1. Make the following changes in httpd.conf:

~~~~~~ {.text}
# To enable compression for json files only
<Directory "/Library/WebServer/Documents">
    # Add this line
    AddOutputFilterByType DEFLATE application/json
</Directory>

# To use pre-compressed file
<IfModule mime_module>

    # Uncommented this line
    AddEncoding x-gzip .gz .tgz

    # Commented this line
    #AddType application/x-gzip .gz .tgz

</IfModule>
~~~~~~