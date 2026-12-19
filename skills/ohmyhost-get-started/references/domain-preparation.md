# Prepare a domain before the first deployment

A customer can authorize Cloudflare before the website is live. Follow the domains Skill to plan the requested hostname and confirm the apply with the customer. Retain the original hostname and idempotency key.

On `domain_ownership_required`, read `domain_paid_status` even if the hostname is `awaiting_deployment`. Ask the DNS administrator to publish the exact `_omh-project.<hostname>` TXT from `validation_records`. Repeat `domain_paid_apply` with the original hostname and key to verify it. Reading status alone cannot verify ownership.

After verification, `awaiting_deployment` means the name is reserved with no routing changes, certificate or domain charges yet. Request optional Cloudflare authorization as a user with a verified ohmyho.st account email. Send the link privately to the DNS admin together with the code. Tell the DNS admin this code through a channel they trust and have them check it matches the value on the confirmation page. Verify consent. Ask before starting a Prod deployment, then verify Prod on the platform address after the authorized deployment. Repeat the same domain apply to activate the hostname. The callback and a successful deployment never switch customer DNS by themselves. A current CLI/MCP is required to read the new state.
