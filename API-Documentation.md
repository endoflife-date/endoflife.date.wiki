Note: The API is currently in Alpha - it is barely documented and just functional. There might be breakage, as we work on improving it. If you face any issues, please [file an issue](https://github.com/endoflife-date/endoflife.date/issues/new).

The API specification is just 3 endpoints:

# `/api/:tool.json`

A list of tool objects, each of which has the following properties (as per OpenAPI Specification)

```yaml
type: object
properties:
  cycle:
    type: number
    description: Release Cycle
  release:
    type: string
    minLength: 10
    description: Release Date for the first release in this cycle
    format: date
    maxLength: 10
  eol:
    type:
      - string
      - boolean
    minLength: 1
    description: End of Life Date for this release cycle
  latest:
    type: string
    minLength: 1
    description: Latest release in this cycle
  link:
    type: string
    minLength: 1
    description: 'Link to changelog for the latest release, if available'
  lts:
    type: boolean
    description: Whether this release cycle has long-term-support (LTS)
  support:
    type:
      - string
      - boolean
    format: date
    minLength: 10
    maxLength: 10
    description: Wheter this release cycle has active support
  cycleShortHand:
    type: string
    description: Optional shorthand name for this release cycle
required:
  - cycle
```

The schema might break for some specific pages, where the headings are overwritten. See the following URLs for example:

- https://endoflife.date/api/ubuntu.json
- https://endoflife.date/api/nodejs.json
- https://endoflife.date/api/python.json

# `/api/:tool/:cycle.json`

Same as the above, but data for only the corresponding release cycle is provided, instead of all. See the following URLs for example:

- https://endoflife.date/api/ubuntu/21.04.json
- https://endoflife.date/api/python/3.9.json
- https://endoflife.date/api/ruby/3.0.json
- https://endoflife.date/api/nodejs/16.json
- https://endoflife.date/api/rhel/RHEL%207.json

# `/api/all.json`

Returns a simple list of tools as strings. You can use each of these as a parameter to the other endpoints.

- https://endoflife.date/api/all.json