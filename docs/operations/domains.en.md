# Custom domains

Use a hostname such as `bot.example.com` to open Nexus. You can also keep using the default `workers.dev` URL. Services that only provide Discord commands don't need a custom domain.

## Before you start

- Manage the domain in the same Cloudflare account as the Worker. Check that you can assign domains to Workers.
- Choose a hostname that no other Worker or DNS record uses. Cloudflare creates the DNS record and certificate.
- Enter just the hostname, such as `bot.example.com`, without `https://` or a trailing slash. Replace `example.com` with your domain.

## Assign a hostname

For Nexus, fill in **Custom domain** (独自ドメイン) during [initial setup](../get-started/index.en.md#install). [Register the URLs with Discord](../get-started/index.en.md#connect) using the completion screen.

For a service, specify the domain [during installation](index.en.md#add) or follow these steps afterward.

1. Open the service in Nexus and enter the hostname under **Custom domains** (独自ドメイン).
2. Select **Assign** (割り当てる) and check that the hostname appears in the list.
3. Once the certificate is ready, open a page that the service exposes at the new URL. The original URL remains available during the transition.

To switch domains, test the new URL and update links and integrations first. Then select **Remove** (解除する) beside the old hostname. The old URL will stop working.

## If assignment fails

The deployment stays in place. Check for conflicting DNS records or Workers. Use `workers.dev` while Cloudflare issues the certificate.

## Change the Nexus URL

Service registration and health checks still use `workers.dev`. Adding a custom domain to Nexus later leaves the `NEXUS_URL` of existing services unchanged. Before disabling the old Nexus URL, update the Discord settings and reinstall any services that reference the old URL.
