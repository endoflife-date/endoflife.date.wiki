If your product or team relies on endoflife.date (especially the API), [please let us know](https://github.com/endoflife-date/endoflife.date/discussions/categories/show-and-tell).

### End-users

- [kics](https://github.com/Checkmarx/kics) uses the API to keep [their Python/PHP versions](https://github.com/Checkmarx/kics/pull/5823) always updated.
- [Kots](https://kots.io/) uses it to [stay on a supported Kubernetes version](https://github.com/replicatedhq/kots/pull/2960)
- [xsar](https://cyclobs.ifremer.fr/static/sarwing_datarmor/xsar/) uses it to run their test-suite on [all currenrently supported Python versions](https://github.com/umr-lops/xsar/pull/90).
- [gradle-dependency-extractor](https://github.com/gradle/github-dependency-extractor) uses it to run their test-suite on [all currently supported Java versions](https://github.com/umr-lops/xsar/pull/90).
- [Django Release Cycle](https://jefftriplett.com/django-release-cycle/) website uses the API to fetch data about Django EOL dates.
- [Drop Python](https://hugovk.github.io/drop-python/) uses it to track PyPI packages using EOL versions of Python.
- <https://github.com/adriens/endoflife.date-neo4j> inserts the EOL data into a Neo4J database for Analysis.
- https://github.com/rikuson/eol.bar (now archived) EOL schedule on graphical interface by generating SVG image representations.
- <https://github.com/andyw8/pocket-ruby/pull/98> uses it to run the test-suite only on [supported Ruby versions](https://github.com/andyw8/pocket-ruby/pull/98)
- Dynatrace [uses the API](https://github.com/endoflife-date/endoflife.date/issues/2362) to verify EOL dates and checking for new OS versions supported by their product.
- Shodan [uses the API](https://github.com/endoflife-date/endoflife.date/discussions/2811) to [tag various software that reached EOL](https://www.shodan.io/search/report?query=tag%3Aeol-product).
- [Vulcan Cyber](https://vulcan.io/) uses the API to [provide EOL information and alerts for hosts](https://help.vulcancyber.com/en/articles/7025263-end-of-life-eol-for-os-version)
- [Renovate Bot](https://renovatebot.com) has [a plugin](https://docs.renovatebot.com/modules/datasource/endoflife-date/) that lets you upgrade to the latest release.
- [Linuxfabrik](https://www.linuxfabrik.ch) is using the API [in their Nagios-compatible Monitoring Plugins](https://github.com/endoflife-date/endoflife.date/discussions/3776).
- [Chainguard](https://www.chainguard.dev/) is using the API to [track EOL dates](https://edu.chainguard.dev/chainguard/chainguard-images/versions/) for various products that they publish images for.
- [Aikido](https://www.aikido.dev/scanners/outdated-eol-software) uses our API to provide scanning for outdated software.
- [JDisc](https://jdisc.com/) uses the API to provide EOL information for a customer's inventory, specific to Windows/Linux OS. [Blog Post](https://jdisc.com/2024/12/20/spot-eol-operating-systems-before-its-too-late/) and [discussion thread](https://jdisc.com/2024/12/20/spot-eol-operating-systems-before-its-too-late/).
- [Thomson Reuters](https://github.com/endoflife-date/endoflife.date/issues/6991) for internal EOL-reporting.
- [Mondoo](https://mondoo.com/) to [power their EOL detection](https://github.com/endoflife-date/endoflife.date/discussions/7608).
- [Metaport](https://getmetaport.com) uses the API to generate maintenance charts for use by Project Managers for maintenance planning.
- An [EOL Software Bot](https://t.me/eol_software_bot) for Telegram by @artemiux that notifies you every Monday. See [discussion thread](https://github.com/endoflife-date/endoflife.date/discussions/8276) and [source code](https://github.com/artemiux/eol-software-bot)
- A [Raycast extension](https://www.raycast.com/csigritz/end-of-life) for MacOS by @csigritz that shows EOL pages inside Raycast.
- [XEOL](https://github.com/xeol-io/xeol), uses the API to implements a scanner for end-of-life (EOL) software and dependencies in container images, filesystems, and SBOMs.
- [endoflife_exporter](https://github.com/reimlima/endoflife_exporter) uses the API to implement a Prometheus Exporter to monitor end of life for a given service.
- [geol](https://github.com/opt-nc/geol) uses the API to expose endoflife.date data on the terminal.
- [Metaport](https://metaport.sh/) is an easy to use (self-hosted, open-source) SaaS platform for EOL scanning targeted to web development agencies.
- [endoflife.ai](https://endoflife.ai/) - An reference site + in-browser scanner for EOL checks.
- [Activist Checklist](https://activistchecklist.org/updates/) hosts an update checker to tell users whether their devices are updated or not.
- [getendoflife.com](https://getendoflife.com/) - Uses the dataset to provide release and EOL Tracking notifications.

### Libraries

These are modules that can be plugged-in to other applications, typically via the CI.

- [latest-python-versions](https://github.com/snok/latest-python-versions) gives you a dynamic Python version matrix for your Github Actions workflows. It uses the [API to determine the oldest supported Python version](https://github.com/snok/latest-python-versions/pull/4).
- [Semaphore](https://github.com/teamfurther/semaphore) parses the API and publishes it for consumption using [Prometheus](https://prometheus.io/docs/instrumenting/exposition_formats/).
- [Deps Report](https://github.com/MeilleursAgents/deps-report) generates a report of the outdated dependencies for a specified project. It uses the API to detect if an [unsuported version of Python is being used](https://github.com/MeilleursAgents/deps-report/pull/10).
- [debian-lts-versions](https://github.com/rcarpio-hbo/debian-lts-versions) fetches the list of Debian LTS versions for use in GitHub Actions. It uses the API to fetch the list of debian versions.
- [dbmisvc-docker](https://github.com/hms-dbmi/dbmisvc-docker) bootstraps docker images and uses the API to ensure a supported OS+Language combination is used.
- [cogeol](https://github.com/open-nudge/cogeol#usage) lets you update your Python `pyproject.toml` using the API automatically to the latest supported Python version.

## API Clients

These are generic API Clients for the endoflife.date API, typically with a CLI interface to query the API and/or a package that can be used in other applications.

URL | Language
--- | ---
https://github.com/hrbrmstr/croaked | R
https://github.com/kobayashi/eol | Go
https://github.com/MatheusRich/end_of_life | Ruby
https://github.com/mcandre/cicada | Go
https://github.com/hugovk/norwegianblue | Python
https://github.com/Coolomina/eol-rb, https://rubygems.org/gems/eol_rb | Ruby
https://git-repo.iml.unibe.ch/iml-open-source/eol-check, https://os-docs.iml.unibe.ch/eol-check/index.html | Bash
https://github.com/alexaandru/eol | Go
https://www.powershellgallery.com/packages/sdwheeler.ReleaseInfo | PowerShell

## Dashboards

- https://the-wright-jamie.dev/lifeline/ by @the-wright-jamie allows you to visualize endoflife.date data for multiple products in a single dashboard, using Gantt charts.