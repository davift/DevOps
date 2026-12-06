# SCS_3958_015 Module 5: Weekly Assignment

Student: Davi Torres

- Weekly Assignment 5:
  - Assess Uber from a current IT requirements perspective and describe which cloud service you recommend for your organization.
  - Support your answer with pros and cons, or benefits that the cloud service will provide.
  - No more than 3 pages (maximum 1,500 words, single-spaced, in 12pt font).

## Paper

## Uber Cloud Services: Current IT Requirements

From the outside, Uber's IT requirements look different from a typical company's. Public articles suggest it runs thousands of microservices, handles more than one million trips per hour, and has spent years building its own platforms for deployment, configuration, and testing. In 2023, it signed seven-year agreements with both Google Cloud and Oracle Cloud, moving most of its data center workloads to a multicloud setup. This suggests three main requirements:

- Very large scalability to accommodate growth and spikes,
- High resiliency against disasters,
- And freedom to move workloads between providers with no vendor lock-in.

## Cloud DevOps Services

All three major providers offer complete DevOps suites. Azure DevOps is, in my opinion, the most focused on vendor lock-in, which makes me wonder why the #2 hyperscaler was skipped in recent agreements, but considered Oracle Cloud, which sits around #5 or #6.

While AWS and GCP offer services for pipelines, builds, deployments, infrastructure as code, and monitoring, Uber evolved, building their own tools and not relying on any external provider for its functions and not locking itself to any of them.

For most organizations, these suites are a good choice. They are fully managed, so teams spend less time maintaining infrastructure, and the tools are integrated with each other from the start. A startup or mid-sized company can build a complete pipeline in days, but Uber seems to be an outlier.

## Why Uber Is a Special Case

For Uber, these benefits matter less. First, Uber already has mature in-house tools, so replacing them would cost time without adding much value. Second, the suites encourage vendor lock-in: pipelines built with one provider's tools, like CloudFormation templates, do not move easily to another cloud. This conflicts with Uber's multicloud strategy, where workloads should be able to run on either provider. Third, the provider controls the roadmap.

## Recommendation

For Uber, I recommend using cloud providers mainly for infrastructure and for a few best-in-class services, rather than for their full DevOps suites. Google Cloud, already one of Uber's partners, fits well because its services are built around Kubernetes, which runs the same way on any cloud. Uber could adopt specific Google services, such as Google Maps or managed databases, where they add clear value, while keeping its pipelines on portable self-managed (sometimes in-house developed) tools.

The trade-off is cost and effort: Uber must keep teams that maintain its own platforms, which a smaller company could not afford. But for an organization of Uber's size, independence from any single vendor is worth that cost.

## Sources

- https://gfmag.com/features/uber-aws-oracle-google-cloud/

- 
