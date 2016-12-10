# Login via Sockets 

 1.	Client Key (private and public) generation (RSA, 2048 Bit)

 2.	Get the StoreID (Play Store, Windows Store, App Store) as String (Serves as ID)

 3.	Establish Socket Connection with `sharknoon.de:7331`

 4.	Create the String to be send over the socket
* Make a String using this format:
```xml
<request>
    <login>
        <storeid>
            [store id]
        </storeid>
        <publickey>
            [clients public key]
        </publickey>
    </login>
</request>
```

* Encrypt it with this Server Public Key`MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAmG8OfhJrkN9/rXLh7auyUPcq7UxmYModYswChY8hIMgZO4m+cxOWopxOptUAYedjA4ZAKGp/P1g6n6YaXvtPQqIbi7G5oCT4vbh0zYFgI3wNCJlKtUX1gb6uCQW3rPinANcPtlZoIyegAsn/OW0FMZtc1x8PN0H1MQTlcCctXdJdotuljeYriO1lkRfb3GsotLIYjciMqIMKGQRQ2Rhj81bnxP9FybdNuVIjlS6Rfx9fzaZ2BKIdm7O7/Dzn9TcSZEOZdOSS7CHMMKr14O26g+bR2HiGWx8AbOH2zP3DMpR9/Y8GUrjO6QPqA+GorICGYWxIlrcm4iYx8740FsDaQQIDAQAB`

* IMPORTANT: THIS IS IN BASE64 ENCODED! (Base64 makes bytes to a String)
5.	Writes the String on to the socket (with a new line at the end, like in Java println())

# Login via Rest

 1.	Client Key (private and public) generation (RSA, 2048 Bit)

 2.	Get the StoreID (Play Store, Windows Store, App Store) as String (Serves as ID)

 3.	Create the String to be send via HTTP POST
* Make a String using this format:
```xml
<request storeId="MaxMustermannOver9000">
    <login>
        <storeid>
            [store id]
        </storeid>
        <publickey>
            [clients public key]
        </publickey>
    </login>
</request>
```

* Encrypt it with this Server Public Key
* `MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAmG8OfhJrkN9/rXLh7auyUPcq7UxmYModYswChY8hIMgZO4m+cxOWopxOptUAYedjA4ZAKGp/P1g6n6YaXvtPQqIbi7G5oCT4vbh0zYFgI3wNCJlKtUX1gb6uCQW3rPinANcPtlZoIyegAsn/OW0FMZtc1x8PN0H1MQTlcCctXdJdotuljeYriO1lkRfb3GsotLIYjciMqIMKGQRQ2Rhj81bnxP9FybdNuVIjlS6Rfx9fzaZ2BKIdm7O7/Dzn9TcSZEOZdOSS7CHMMKr14O26g+bR2HiGWx8AbOH2zP3DMpR9/Y8GUrjO6QPqA+GorICGYWxIlrcm4iYx8740FsDaQQIDAQAB`

* IMPORTANT: THIS IS IN BASE64 ENCODED! (Base64 makes bytes to a String)

* NOTICE: I know that the storeId is redundant, this is because the socket connection doesn't need to send every time the storeId. To keep it backwards compatible, this was necessary.


FOURTH (GITHUB formatting 👎). Put the String you've just created in Step 3 in the Body of the POST Command and send it to "sharknoon.de:7332/api/request":

