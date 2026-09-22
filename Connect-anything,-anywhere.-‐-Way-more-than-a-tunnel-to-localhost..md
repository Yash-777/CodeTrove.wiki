#### [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)

Securely connect your origin servers, APIs, and services to Cloudflare with post-quantum encrypted tunnels — no public IPs required.

How it works ([Create a locally-managed tunnel](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/create-local-tunnel/))
 * Install cloudflared on your server or network.
 * cloudflared establishes outbound, post-quantum encrypted connections to Cloudflare — no inbound ports or firewall changes required.
 * Map public hostnames to local services (for example, app.example.com to http://localhost:8080).
 * Traffic flows through Cloudflare's network to your origin, with full CDN and security applied.

#### [ngrok](https://ngrok.com/)

Connect anything, anywhere.

ngrok is developer infrastructure that routes and secures traffic to your apps, APIs, and AI models.

```
https://dashboard.ngrok.com/products
https://dashboard.ngrok.com/get-started/share-localhost
```

Share Localhost: Put your local app on a public URL
 * Demo on a stable, auth-protected URL without deploying
 * Test webhooks and replay them anytime
 * Connect ChatGPT/Claude to MCP servers running on your laptop

**Add to existing app**

Install the ngrok SDK in your Node.js app

```ps
npm install @ngrok/ngrok
```

Add ngrok to your app: `index.js`
```js
const ngrok = require("@ngrok/ngrok");
 
async function forwardToApp() {
	const forwarder = await ngrok.forward({
		addr: "localhost:8085",
		authtoken_from_env: true,
		domain: "handcraft-unnamable-backstage.ngrok-free.dev",
	});
	console.log(`Available at: ${forwarder.url()}`);
}
 
forwardToApp();
```

---

##### [pyngrok](https://pyngrok.readthedocs.io/en/stable/index.html)

[pyngrok](https://github.com/alexdlaird/pyngrok) is a Python wrapper that manages the [ngrok](https://ngrok.com/) binary, letting you open secure public tunnels straight from your local development environment using Python code or the command line.