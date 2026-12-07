<div align="center"> <a href="https://fastify.dev/">
    <img
      src="https://github.com/fastify/graphics/raw/HEAD/fastify-landscape-outlined.svg"
      width="650"
      height="auto"
    />
  </a>
</div>

<div align="center">

[![CI](https://github.com/fastify/fastify/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/ci.yml)
[![Package Manager
CI](https://github.com/fastify/fastify/workflows/package-manager-ci/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/package-manager-ci.yml)
[![Web
SIte](https://github.com/fastify/fastify/workflows/website/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/website.yml)
[![neostandard javascript style](https://img.shields.io/badge/code_style-neostandard-brightgreen?style=flat)](https://github.com/neostandard/neostandard)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/7585/badge)](https://bestpractices.coreinfrastructure.org/projects/7585)

</div>

<div align="center">

[![NPM
version](https://img.shields.io/npm/v/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![NPM
downloads](https://img.shields.io/npm/dm/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![Security Responsible
Disclosure](https://img.shields.io/badge/Security-Responsible%20Disclosure-yellow.svg)](https://github.com/fastify/fastify/blob/main/SECURITY.md)
[![Discord](https://img.shields.io/discord/725613461949906985)](https://discord.gg/fastify)
[![Contribute with Gitpod](https://img.shields.io/badge/Contribute%20with-Gitpod-908a85?logo=gitpod&color=blue)](https://gitpod.io/#https://github.com/fastify/fastify)
![Open Collective backers and sponsors](https://img.shields.io/opencollective/all/fastify)

</div>

<br />

# TL;DR

* [Fastify](https://github.com/fastify/fastify) is a fast and low overhead web framework for Node.js.
* This package shows how fast it is compared to other JS frameworks: these benchmarks do not pretend to represent a real-world scenario, but they give a **good indication of the framework overhead**.
* The benchmarks are run automatically on GitHub actions, which means they run on virtual hardware that can suffer from the "noisy neighbor" effect; this means that the results can vary.
* For metrics (cold-start) see [metrics.md](./METRICS.md)

# Requirements

To be included in this list, the framework should captivate users' interest. We have identified the following minimal requirements:
- **Ensure active usage**: a minimum of 500 downloads per week
- **Maintain an active repository** with at least one event (comment, issue, PR) in the last month
- The framework must use the **Node.js** HTTP module

# Usage

Clone this repo. Then

```
node ./benchmark [arguments (optional)]
```

#### Arguments

* `-h`: Help on how to use the tool.
* `compare`: Get comparative data for your benchmarks.

> You may also compare all test results, at once, in a single table; `benchmark compare -t`

> You can also extend the comparison table with percentage values based on fastest result; `benchmark compare -p`
# Benchmarks

* __Machine:__ linux x64 | 4 vCPUs | 15.6GB Mem
* __Node:__ `v20.20.2`
* __Run:__ Mon Dec 07 2026 07:27:02 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| fastify                  | 5.12.8   | ✓      | 71995.6    | 13.44        | 12.91         |
| bare                     | v20.20.2 | ✗      | 71185.2    | 13.52        | 12.70         |
| frourio                  | 1.3.1    | ✓      | 70525.2    | 13.65        | 12.65         |
| rayo                     | 1.4.6    | ✓      | 69688.4    | 13.84        | 12.43         |
| polka                    | 0.5.2    | ✓      | 69614.8    | 13.86        | 12.41         |
| connect                  | 3.7.0    | ✗      | 68979.6    | 14.01        | 12.30         |
| server-base              | 7.1.32   | ✗      | 68667.6    | 14.10        | 12.24         |
| server-base-router       | 7.1.32   | ✓      | 68310.8    | 14.19        | 12.18         |
| micro                    | 10.0.2   | ✗      | 65796.8    | 14.71        | 11.73         |
| connect-router           | 1.3.8    | ✓      | 64964.4    | 14.88        | 11.58         |
| micro-route              | 2.5.0    | ✓      | 64129.6    | 15.07        | 11.44         |
| polkadot                 | 1.0.0    | ✗      | 62771.6    | 15.43        | 11.19         |
| hono                     | 4.13.23  | ✓      | 61258.4    | 15.85        | 10.05         |
| 0http                    | 4.4.0    | ✓      | 61160.8    | 15.86        | 10.91         |
| adonisjs                 | 7.8.1    | ✓      | 59808.0    | 16.22        | 10.67         |
| restana                  | v5.2.0   | ✓      | 58738.4    | 16.52        | 10.47         |
| koa                      | 2.16.4   | ✗      | 56705.6    | 17.16        | 10.11         |
| h3-router                | 1.15.11  | ✓      | 56283.2    | 17.27        | 10.04         |
| take-five                | 2.0.0    | ✓      | 55255.2    | 17.59        | 19.87         |
| koa-isomorphic-router    | 1.0.1    | ✓      | 53714.4    | 18.10        | 9.58          |
| restify                  | 11.1.0   | ✓      | 52878.4    | 18.39        | 9.53          |
| koa-router               | 13.1.1   | ✓      | 51890.4    | 18.79        | 9.25          |
| h3                       | 1.15.11  | ✗      | 51549.6    | 18.90        | 9.19          |
| microrouter              | 3.1.3    | ✓      | 47296.8    | 20.67        | 8.43          |
| hapi                     | 21.4.14  | ✓      | 46085.6    | 21.22        | 8.22          |
| fastify-big-json         | 5.12.8   | ✓      | 15121.4    | 65.59        | 173.98        |
| express                  | 5.3.0    | ✓      | 14594.2    | 67.99        | 2.60          |
| frourio-express          | 1.3.1    | ✓      | 14465.2    | 68.59        | 2.58          |
| express-with-middlewares | 5.3.0    | ✓      | 12691.8    | 78.23        | 4.72          |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
