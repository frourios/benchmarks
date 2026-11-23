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
* __Run:__ Mon Nov 23 2026 06:56:27 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| fastify                  | 5.12.8   | ✓      | 74136.0    | 13.03        | 13.29         |
| connect                  | 3.7.0    | ✗      | 73100.8    | 13.17        | 13.04         |
| bare                     | v20.20.2 | ✗      | 72928.8    | 13.24        | 13.01         |
| rayo                     | 1.4.6    | ✓      | 72435.2    | 13.30        | 12.92         |
| polka                    | 0.5.2    | ✓      | 72173.2    | 13.35        | 12.87         |
| frourio                  | 1.3.1    | ✓      | 71289.6    | 13.50        | 12.78         |
| server-base              | 7.1.32   | ✗      | 71078.0    | 13.55        | 12.67         |
| server-base-router       | 7.1.32   | ✓      | 70539.2    | 13.67        | 12.58         |
| connect-router           | 1.3.8    | ✓      | 68331.6    | 14.12        | 12.19         |
| micro                    | 10.0.2   | ✗      | 68052.0    | 14.19        | 12.14         |
| micro-route              | 2.5.0    | ✓      | 67121.2    | 14.44        | 11.97         |
| 0http                    | 4.4.0    | ✓      | 65551.6    | 14.75        | 11.69         |
| polkadot                 | 1.0.0    | ✗      | 62810.8    | 15.42        | 11.20         |
| hono                     | 4.13.20  | ✓      | 62676.0    | 15.46        | 10.28         |
| adonisjs                 | 7.8.1    | ✓      | 61593.6    | 15.74        | 10.98         |
| restana                  | v5.2.0   | ✓      | 60496.0    | 16.03        | 10.79         |
| h3                       | 1.15.11  | ✗      | 59159.2    | 16.41        | 10.55         |
| koa                      | 2.16.4   | ✗      | 59044.8    | 16.44        | 10.53         |
| h3-router                | 1.15.11  | ✓      | 58359.2    | 16.64        | 10.41         |
| take-five                | 2.0.0    | ✓      | 57621.6    | 16.87        | 20.72         |
| restify                  | 11.1.0   | ✓      | 55952.8    | 17.37        | 10.08         |
| koa-isomorphic-router    | 1.0.1    | ✓      | 55760.8    | 17.44        | 9.94          |
| koa-router               | 13.1.1   | ✓      | 52964.8    | 18.36        | 9.45          |
| microrouter              | 3.1.3    | ✓      | 48950.4    | 19.93        | 8.73          |
| hapi                     | 21.4.13  | ✓      | 47983.2    | 20.34        | 8.56          |
| fastify-big-json         | 5.12.8   | ✓      | 15602.0    | 63.56        | 179.51        |
| express                  | 5.3.0    | ✓      | 14699.8    | 67.49        | 2.62          |
| frourio-express          | 1.3.1    | ✓      | 14355.0    | 69.12        | 2.56          |
| express-with-middlewares | 5.3.0    | ✓      | 12872.8    | 77.13        | 4.79          |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
