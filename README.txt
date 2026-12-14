LAYALI ALIRAQ - QR MENU  (static website, koi backend nahi)

AZURE PAR DEPLOY (Static Web Apps, Free plan)
1. portal.azure.com -> Create a resource -> "Static Web App" -> Plan: Free,
   Deployment source: "Other" -> Create.
2. Resource khol kar "Manage deployment token" se token copy karein.
3. PC par Node.js install ho to is folder ke bahar se:
      npm i -g @azure/static-web-apps-cli
      swa deploy ./site --deployment-token <TOKEN> --env production
   (./site = yehi folder jis mein index.html hai)
4. Azure jo URL de (xxxx.azurestaticapps.net) wohi site ka link hai.

TABLE QR / NFC
Har table ka alag link: https://<your-url>/?table=1 , ?table=2 ...
Us link ka QR code ya NFC tag (URL record) bana lein. Table number order mein khud aa jata hai.

SETTINGS (phone, WhatsApp, timing) : config.js
PRICE ADD KARNA : menu.js mein item ka "price": null ko number (e.g. 45) kar dein,
                  price aur total khud nazar aane lagenge.
Orders customer ke phone se restaurant ke WhatsApp number par jate hain.
