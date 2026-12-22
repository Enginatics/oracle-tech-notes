# Oracle Tech Notes

Practical notes from the Enginatics team on running and upgrading Oracle E-Business Suite and the platforms around it: tech stack upgrades, database and operating system upgrades, and other work we do on our own and our customers' environments.

Each topic describes what we did, in what order, what went wrong and how we solved it. The notes complement Oracle's documentation; they do not replace it. Where Oracle documents a step, we name the My Oracle Support document by its ID and title, and you need your own support account to read it.

## Topics

| Topic | Tested with | Last reviewed |
|---|---|---|
| [EBS 12.2: updating to the Next Generation Technology Stack](topics/ebs-next-gen-tech-stack/README.md) | EBS 12.2.15, DB 19.33, OL 8.10 | 2026-12-21 |
| [Enterprise Command Center: upgrading the framework from V13 to V16](topics/ecc-v13-to-v16/README.md) | ECC V13 to V16, EBS 12.2.15, DB 19.33, OL 7.6 | 2026-12-22 |

## How to use these notes

- Read Oracle's documentation for your exact release first. Our notes record one path that worked for us, on the versions named at the top of each topic.
- Test every step on a non-production copy of your environment.
- Hostnames, users, paths and SIDs in the examples are placeholders (see [CONTRIBUTING.md](CONTRIBUTING.md)).

Questions and corrections are welcome as GitHub issues.

## About Enginatics

Enginatics develops [Blitz Report](https://www.enginatics.com), the reporting and data upload tool for Oracle E-Business Suite.

## Disclaimer

These notes are provided as is, without warranty of any kind. Use them at your own risk, and back up your systems before changing them. Enginatics is not liable for any damage resulting from their use.

Oracle, Java, MySQL and NetSuite are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners. Enginatics is not affiliated with, sponsored or endorsed by Oracle.

## License

Text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), scripts and code under the [MIT License](LICENSE-CODE). See [LICENSE.md](LICENSE.md).
