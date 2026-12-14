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
* __Run:__ Mon Dec 14 2026 13:36:00 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| bare                     | v20.20.2 | ✗      | 72325.2    | 13.31        | 12.90         |
| fastify                  | 5.12.9   | ✓      | 71390.0    | 13.48        | 12.80         |
| connect                  | 3.7.0    | ✗      | 71240.4    | 13.51        | 12.70         |
| polka                    | 0.5.2    | ✓      | 71118.4    | 13.53        | 12.68         |
| frourio                  | 1.3.1    | ✓      | 70825.6    | 13.60        | 12.70         |
| rayo                     | 1.4.6    | ✓      | 69900.4    | 13.79        | 12.47         |
| server-base              | 7.1.32   | ✗      | 69838.0    | 13.80        | 12.45         |
| server-base-router       | 7.1.32   | ✓      | 69579.6    | 13.85        | 12.41         |
| connect-router           | 1.3.8    | ✓      | 67544.0    | 14.36        | 12.05         |
| hono                     | 4.13.27  | ✓      | 63516.0    | 15.24        | 10.42         |
| micro                    | 10.0.2   | ✗      | 63464.8    | 15.25        | 11.32         |
| polkadot                 | 1.0.0    | ✗      | 63160.0    | 15.33        | 11.26         |
| micro-route              | 2.5.0    | ✓      | 62169.6    | 15.59        | 11.09         |
| adonisjs                 | 7.8.1    | ✓      | 61116.8    | 15.89        | 10.90         |
| 0http                    | 4.4.0    | ✓      | 60328.8    | 16.09        | 10.76         |
| restana                  | v5.2.0   | ✓      | 58600.0    | 16.57        | 10.45         |
| koa                      | 2.16.4   | ✗      | 57100.8    | 17.01        | 10.18         |
| h3                       | 1.15.11  | ✗      | 56785.6    | 17.11        | 10.13         |
| koa-isomorphic-router    | 1.0.1    | ✓      | 55153.6    | 17.64        | 9.84          |
| take-five                | 2.0.0    | ✓      | 54931.2    | 17.70        | 19.75         |
| h3-router                | 1.15.11  | ✓      | 54673.6    | 17.79        | 9.75          |
| restify                  | 11.1.0   | ✓      | 54196.8    | 17.97        | 9.77          |
| koa-router               | 13.1.1   | ✓      | 51348.0    | 18.98        | 9.16          |
| hapi                     | 21.4.14  | ✓      | 46416.8    | 21.07        | 8.28          |
| microrouter              | 3.1.3    | ✓      | 45396.8    | 21.53        | 8.10          |
| fastify-big-json         | 5.12.9   | ✓      | 15445.0    | 64.23        | 177.71        |
| express                  | 5.3.0    | ✓      | 14571.6    | 68.08        | 2.60          |
| frourio-express          | 1.3.1    | ✓      | 14409.0    | 68.86        | 2.57          |
| express-with-middlewares | 5.3.0    | ✓      | 12950.6    | 76.64        | 4.82          |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
