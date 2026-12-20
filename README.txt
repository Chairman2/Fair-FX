DERIV AI HYBRID MASTER — WEBSITE PROTOTYPE

WHAT THIS IS
A responsive black-and-gold website preview. It is not yet connected to Deriv and cannot place trades. No credentials are requested or stored.

OPEN
1. Extract the ZIP file.
2. Open index.html in a browser, or upload the folder to a static website host.
3. The page is designed for mobile and desktop screens.

NEXT REQUIRED DEVELOPMENT
A production system needs a registered Deriv OAuth 2.0 application, a secure HTTPS backend to handle the OAuth code exchange and short-lived access tokens, and an authenticated Deriv WebSocket connection. Do not put a client secret or permanent API token in browser JavaScript.

Official references:
https://developers.deriv.com/docs/intro/authentication/
https://developers.deriv.com/docs/intro/oauth/
https://developers.deriv.com/docs/intro/api-overview/

IMPORTANT
Automatic trading is deliberately disabled in this prototype. Before enabling it, the strategy must be implemented, validated on historical/demo data, and given strict stake, daily-loss, and emergency-stop controls. No profit is guaranteed.
