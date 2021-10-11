# DK Hostmaster Sandbox Environment Wiki

This Wiki is aimed at documenting the sandbox environment offered by DK Hostmaster, the environment is aimed at supporting developers in regard to integration and client development activities.

## Service Deployment

|                                | Production                                                                                                                           | Sandbox                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| DAS Service version            | [2.0.0](https://github.com/DK-Hostmaster/das-service-specification/wiki/Release-Notes#release-200)                                   | [2.0.0](https://github.com/DK-Hostmaster/das-service-specification/wiki/Release-Notes#release-200) |
| DAS Specification revision     | [2.0](https://github.com/DK-Hostmaster/das-service-specification/releases/tag/2.0)                                                   | [2.0](https://github.com/DK-Hostmaster/das-service-specification/tree/2.0) |
| _Domain Application Processor_ | 6.0.0                                                                                                                                | 5.0.2 :arrow_heading_down: |
| _ECDS_                         | 0.35.0                                                                                                                               | 0.35.0 |
| _PAPI_                         | 2.0.2                                                                                                                                | 2.0.0 :arrow_heading_down: |
| _Simulator_                    | 0.29.0                                                                                                                               | 0.29.0 |
| DSU Service version            | [3.0.1](https://github.com/DK-Hostmaster/dsu-service-specification/wiki/Release-Notes#release-301-of-the-dsu-service)                | [3.0.1](https://github.com/DK-Hostmaster/dsu-service-specification/wiki/Release-Notes#release-301-of-the-dsu-service) |
| DSU Specification revision     | [3.0](https://github.com/DK-Hostmaster/dsu-service-specification/releases/tag/3.0)                                                   | [3.0](https://github.com/DK-Hostmaster/dsu-service-specification/tree/3.0) |
| EPP Service version            | [4.0.5](https://github.com/DK-Hostmaster/epp-service-specification/wiki/Release-Notes#release-405-of-the-epp-service)                | [4.0.4](https://github.com/DK-Hostmaster/epp-service-specification/wiki/Release-Notes#release-404-of-the-epp-service) :arrow_heading_down: |
| EPP Specification revision     | [4.1](https://github.com/DK-Hostmaster/epp-service-specification/tree/4.1)                                                           | [4.1](https://github.com/DK-Hostmaster/epp-service-specification/tree/4.1) |
| EPP XSD revision               | [4.3](https://github.com/DK-Hostmaster/epp-xsd-files/tree/4.3)                                                                       | [4.3](https://github.com/DK-Hostmaster/epp-xsd-files/tree/4.3) |
| NSU Service version            | [2.0.0](https://github.com/DK-Hostmaster/nsu-service-specification/wiki/Release-Notes#release-200-of-the-ns-update-service-nsu)      | N/A |
| NSU Specification revision     | [2.1](https://github.com/DK-Hostmaster/nsu-service-specification/tree/2.1)                                                           | N/A |
| RP Service version             | [3.0.4](https://github.com/DK-Hostmaster/rp-service-specification/wiki/Release-Notes#release-304-of-the-registrar-portal-service-rp) | [3.0.1](https://github.com/DK-Hostmaster/rp-service-specification/wiki/Release-Notes#release-301-of-the-registrar-portal-service-rp) :arrow_heading_down: |
| RP Specification revision      | [3.0](https://github.com/DK-Hostmaster/rp-service-specification/tree/3.0)                                                            | [3.0](https://github.com/DK-Hostmaster/rp-service-specification/tree/3.0) |
| SB Service version             | [5.1.0](https://github.com/DK-Hostmaster/sb-service-specification/wiki/Release-Notes#release-510-of-the-self-service-portal-sb)      | N/A |
| SB Specification revision      | [5.1](https://github.com/DK-Hostmaster/sb-service-specification/tree/5.1)                                                            | N/A |
| WHOIS Service version          | [5.0.1](https://github.com/DK-Hostmaster/whois-service-specification/wiki/Release-Notes#release-501-of-the-whois-service)            | [5.0.1](https://github.com/DK-Hostmaster/whois-service-specification/wiki/Release-Notes#release-501-of-the-whois-service) |
| WHOIS Specification revision   | [5.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/5.0)                                                         | [5.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/5.0) |
| WHOIS API Service version      | [4.0.2](https://github.com/DK-Hostmaster/whois-rest-service-specification/wiki/Release-Notes#release-402-of-the-whois-api-service)   | [4.0.2](https://github.com/DK-Hostmaster/whois-rest-service-specification/wiki/Release-Notes#release-402-of-the-whois-api-service) |
| WHOIS API Service revision     | [4.2](https://github.com/DK-Hostmaster/whois-rest-service-specification/tree/4.2)                                                    | [4.2](https://github.com/DK-Hostmaster/whois-rest-service-specification/tree/4.2) |

:arrow_heading_down: indicates a service/component version is falling behind
