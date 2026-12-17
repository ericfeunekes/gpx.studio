# Hosting and routing plan

Start with the existing GPX Studio editor on Cloudflare static hosting and a local GraphHopper instance for one region. Move the router to an always-available host if it needs to work while the development machine is offline. The editor, routing API, and map overlays can be deployed independently.

## What the fork already provides

- The SvelteKit site uses `adapter-static` and writes to `website/build`. Build the Rust/Wasm engine before building the site. The default MapTiler style needs the documented client key. Verify that the largest generated asset fits the hosting limit. [Upstream build instructions](../README.md#development)
- The Run/hike profile sends anchors to the upstream GraphHopper endpoint. Make that URL configurable and default to the upstream endpoint so the editor can still run without our backend. Water and rail use a separate BRouter path. [Routing client](../website/src/lib/components/toolbar/tools/routing/routing.ts)
- The existing map controls accept WMS, WMTS and MapLibre style JSON URLs. Start with one small MapLibre overlay backed by versioned GeoJSON for crossing locations and types. Move large layers to tiles or object storage when their size warrants it. [Map layer docs](https://gpx.studio/help/map-controls)

## Where each piece runs

| Host | Good fit | Cost and operational tradeoff |
| --- | --- | --- |
| [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) or [Pages](https://developers.cloudflare.com/pages/platform/limits/) | Editor, small overlays and a lightweight API or MCP gateway | Static asset requests are free. Worker code has request and runtime limits. A normal Worker is not a Java host. Pages has a 25 MiB limit per asset. |
| [Local GraphHopper with a Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) | First prototype for a single region and an existing, always-on machine | Reuse local disk for the routing graph. A protected tunnel gives remote clients access when the machine is online. Start with loopback only. |
| [Fly.io Machines](https://fly.io/pricing/) | A JVM with a persistent volume, available independently of the development machine | The current Free plan includes $5 of monthly usage, covering compute, volumes and other eligible usage. A larger or always-on machine plus a volume may exceed the allowance and move to usage billing. Size it against measured memory and disk. |
| [Google Cloud Run](https://cloud.google.com/run/pricing) | An intermittently used container that can start fast from a prepared graph | Request-based free allowance includes 180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests monthly, priced against us-central1. Test cold starts and separate storage, image and egress charges. Keeping a minimum instance warm changes the cost. |
| [Cloudflare Containers](https://developers.cloudflare.com/containers/platform/pricing/) | Keeping the gateway and a containerized router with one provider | Requires Workers Paid, starting at US$5/month. Container disk is ephemeral by default, so use a prepared graph and measure restart time and memory before choosing it. [Filesystem behaviour](https://developers.cloudflare.com/containers/faq/) |

Consider [R2](https://developers.cloudflare.com/r2/pricing/) only if overlay or graph artifacts outgrow the static deployment. Keep public map assets separate from private route exports. An object store can distribute a prepared graph, but the router still needs suitable local access to serve it.

## Routing and agent access

1. **Get a local baseline.** Use a regional OpenStreetMap extract and the GraphHopper foot profile. Measure graph import time, graph size, steady memory, and cold and warm route latency. Use public test endpoints and keep the built graph out of Git. [GraphHopper setup](https://github.com/graphhopper/graphhopper/blob/master/docs/core/quickstart-from-source.md)
2. **Add visible crossing data and test one routing rule.** For a public Halifax fixture, verify that a required crosswalk is present on the returned geometry and that a specifically excluded crossing is absent. The display layer and routing rules can share source records, but GraphHopper must consume the rule through graph data, routing configuration or explicit via points. Start with via points. Import richer crossing attributes when the general rule needs them. Add time-of-day traffic as a preference once the crossing check is reliable.
3. **Expose one compute-only route operation.** A small `POST /v1/routes/plan` can accept ordered stops, a profile, a target distance and crossing constraints. Return route geometry, GPX, distance by leg, routing constraints actually applied and any data gaps. Keep route calculations independent of browser state. Add a thin MCP tool over the same operation using Streamable HTTP once the input and output are stable. [Cloudflare MCP transport](https://developers.cloudflare.com/agents/model-context-protocol/protocol/transport/)
4. **Deploy after measuring.** Use Cloudflare for the static editor and gateway. Compare a Fly Machine with a persistent volume against Cloud Run using the same prepared graph. Keep credentials, personal routes and user locations out of the public repository. Authenticate remote route requests and avoid logging raw coordinates by default.

Pricing checked December 2026 in USD. No services are provisioned by this plan.
