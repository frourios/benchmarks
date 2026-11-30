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
* __Run:__ Mon Nov 30 2026 07:27:00 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| fastify                  | 5.12.8   | ✓      | 45634.4    | 21.41        | 8.18          |
| bare                     | v20.20.2 | ✗      | 45558.4    | 21.44        | 8.13          |
| frourio                  | 1.3.1    | ✓      | 45505.6    | 21.47        | 8.16          |
| polka                    | 0.5.2    | ✓      | 44608.8    | 21.92        | 7.96          |
| rayo                     | 1.4.6    | ✓      | 44348.2    | 22.07        | 7.91          |
| connect                  | 3.7.0    | ✗      | 44170.4    | 22.15        | 7.88          |
| server-base              | 7.1.32   | ✗      | 43970.6    | 22.25        | 7.84          |
| server-base-router       | 7.1.32   | ✓      | 43401.6    | 22.53        | 7.74          |
| polkadot                 | 1.0.0    | ✗      | 42944.8    | 22.79        | 7.66          |
| micro                    | 10.0.2   | ✗      | 42532.0    | 23.01        | 7.59          |
| connect-router           | 1.3.8    | ✓      | 42339.2    | 23.11        | 7.55          |
| 0http                    | 4.4.0    | ✓      | 41920.2    | 23.35        | 7.48          |
| h3-router                | 1.15.11  | ✓      | 41035.8    | 23.87        | 7.32          |
| h3                       | 1.15.11  | ✗      | 40931.0    | 23.94        | 7.30          |
| micro-route              | 2.5.0    | ✓      | 40907.2    | 23.94        | 7.30          |
| adonisjs                 | 7.8.1    | ✓      | 40182.4    | 24.39        | 7.17          |
| restana                  | v5.2.0   | ✓      | 39934.6    | 24.55        | 7.12          |
| hono                     | 4.13.23  | ✓      | 37779.8    | 25.97        | 6.20          |
| koa                      | 2.16.4   | ✗      | 34570.8    | 28.42        | 6.17          |
| take-five                | 2.0.0    | ✓      | 34364.8    | 28.60        | 12.35         |
| restify                  | 11.1.0   | ✓      | 33440.0    | 29.39        | 6.03          |
| koa-isomorphic-router    | 1.0.1    | ✓      | 32733.4    | 30.04        | 5.84          |
| koa-router               | 13.1.1   | ✓      | 32422.2    | 30.34        | 5.78          |
| hapi                     | 21.4.14  | ✓      | 30854.8    | 31.92        | 5.50          |
| microrouter              | 3.1.3    | ✓      | 28833.2    | 34.17        | 5.14          |
| fastify-big-json         | 5.12.8   | ✓      | 12183.2    | 81.52        | 140.17        |
| express                  | 5.3.0    | ✓      | 9985.4     | 99.50        | 1.78          |
| frourio-express          | 1.3.1    | ✓      | 9891.5     | 100.50       | 1.76          |
| express-with-middlewares | 5.3.0    | ✓      | 8423.6     | 118.09       | 3.13          |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
