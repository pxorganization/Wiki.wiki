## Apache στον Server μας
## Scripting στον Server μας
## Zerotier στον Server μας
## WinSCP
## Cloudflare Tunnel στον Server μας



## Cluster με Server

## Rest API Στον σερβερ μας


#### Spring Boot
#### postman

**Η Postman είναι μια εταιρεία λογισμικού που προσφέρει μια πλατφόρμα API για προγραμματιστές για να σχεδιάσουν, να δημιουργήσουν, να δοκιμάσουν και να συνεργαστούν σε API.**


JavaScript random

**Σημαντικο παράδειγμα**

[https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module](https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module)

**Κανει format μια μεταβλητη αυτοματα στο καθε κερμα**
> const price = 143450;
>
> console.log(new Intl.NumberFormat('en-US').format(price)); // 143,450
>
> console.log(new Intl.NumberFormat('en-IN').format(price)); // 1,43,450
>
> console.log(new Intl.NumberFormat('en-DE').format(price)); // 143.450

**Μερικα παραδειγματα**

`// format number to US dollar`
`let USDollar = new Intl.NumberFormat('en-US', {`
    `style: 'currency',`
    `currency: 'USD',`
`});`

`// format number to British pounds`
`let pounds = Intl.NumberFormat('en-GB', {`
    `style: 'currency',`
    `currency: 'GBP',`
`});`

`// format number to Indian rupee`
`let rupee = new Intl.NumberFormat('en-IN', {`
    `style: 'currency',`
    `currency: 'INR',`
`});`

`// format number to Euro`
`let euro = Intl.NumberFormat('en-DE', {`
    `style: 'currency',`
    `currency: 'EUR',`
`});`

`console.log('Dollars: ' + USDollar.format(price));`
`// Dollars: 43,450.00`

`console.log(`Pounds: ${pounds.format(price)}`);`
`// Pounds: £143,450.00`

`console.log('Rupees: ' + rupee.format(price));`
`// Rupees: ₹1,43,450.00`

`console.log(`Euro: ${euro.format(price)}`);`
`// Euro: €143,450.00`

