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
* __Run:__ Mon Dec 21 2026 05:08:53 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| bare                     | v20.20.2 | ✗      | 60690.4    | 15.98        | 10.82         |
| connect                  | 3.7.0    | ✗      | 60235.2    | 16.11        | 10.74         |
| fastify                  | 5.12.10  | ✓      | 58846.4    | 16.50        | 10.55         |
| take-five                | 2.0.0    | ✓      | 58288.0    | 16.66        | 20.96         |
| frourio                  | 1.3.1    | ✓      | 57204.0    | 16.99        | 10.26         |
| connect-router           | 1.3.8    | ✓      | 56906.4    | 17.07        | 10.15         |
| rayo                     | 1.4.6    | ✓      | 56735.2    | 17.12        | 10.12         |
| server-base-router       | 7.1.32   | ✓      | 56267.2    | 17.27        | 10.03         |
| server-base              | 7.1.32   | ✗      | 55944.0    | 17.38        | 9.98          |
| adonisjs                 | 7.8.1    | ✓      | 52988.8    | 18.37        | 9.45          |
| polka                    | 0.5.2    | ✓      | 52020.8    | 18.73        | 9.28          |
| micro-route              | 2.5.0    | ✓      | 51700.0    | 18.85        | 9.22          |
| hono                     | 4.13.27  | ✓      | 51196.0    | 19.03        | 8.40          |
| micro                    | 10.0.2   | ✗      | 50602.4    | 19.26        | 9.02          |
| 0http                    | 4.4.0    | ✓      | 49415.2    | 19.74        | 8.81          |
| restify                  | 11.1.0   | ✓      | 47534.4    | 20.54        | 8.57          |
| restana                  | v5.2.0   | ✓      | 46812.8    | 20.86        | 8.35          |
| polkadot                 | 1.0.0    | ✗      | 46276.8    | 21.11        | 8.25          |
| koa                      | 2.16.4   | ✗      | 45000.0    | 21.72        | 8.03          |
| h3-router                | 1.15.11  | ✓      | 44800.0    | 21.82        | 7.99          |
| koa-isomorphic-router    | 1.0.1    | ✓      | 43050.4    | 22.73        | 7.68          |
| hapi                     | 21.4.14  | ✓      | 42459.2    | 23.04        | 7.57          |
| microrouter              | 3.1.3    | ✓      | 41329.6    | 23.69        | 7.37          |
| koa-router               | 13.1.1   | ✓      | 40713.6    | 24.06        | 7.26          |
| h3                       | 1.15.11  | ✗      | 38379.4    | 25.55        | 6.84          |
| fastify-big-json         | 5.12.10  | ✓      | 17234.0    | 57.50        | 198.29        |
| express                  | 5.3.0    | ✓      | 13815.4    | 71.83        | 2.46          |
| frourio-express          | 1.3.1    | ✓      | 13434.4    | 73.91        | 2.40          |
| express-with-middlewares | 5.3.0    | ✓      | 12333.8    | 80.52        | 4.59          |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
