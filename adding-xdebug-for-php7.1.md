Download newest version of xdebug -in this case xdebug 2.5.5

    wget -O ~/xdebug-2.5.5.tgz http://xdebug.org/files/xdebug-2.5.5.tgz    

Unpack the downloaded file with:    tar -xvzf xdebug-2.5.5.tgz    
Run:`    cd xdebug-2.5.5    `

Run:`    phpize     `(if not having, need to install php7.1-dev)

Run:`    ./configure    `

Run:`    make    `

Run:`    cp modules/xdebug.so /usr/lib/php/20151012    `

Edit /etc/php/7.0/cli/php.ini and fpm and add the line
`    zend_extension = /usr/lib/php/20151012/xdebug.so    `
