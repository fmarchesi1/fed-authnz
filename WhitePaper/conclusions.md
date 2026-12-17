# 5. Conclusions: Way Forward

This chapter summarizes the key findings and outlines the recommended path forward for implementing federated authentication and authorization in Earth Observation systems.

## 5.1 Call to Action/Recommendation

CEOS WGISS should invite two member agencies to test access to one protected Earth observation resource across their platforms. One agency would authenticate the user and supply an entitlement that shows the user has permission to use the resource. The agency hosting the resource would decide whether to grant access under its own policy.

The bilateral ESA-DLR demonstrator provides a starting point for signing in with a home account and requesting data from a partner repository. It used open data to simulate access restrictions. The NASA ESDIS contribution describes a curator workflow with permission to edit only records the curator owns. The ESA/NASA MAAP contribution describes a proposed next step, in which the hosting platform uses a BIOMASS entitlement from the user's home side. [Contributed use cases](use-cases-definition.md)

The participating agencies should agree on the minimum identity information to exchange, name the operator responsible for each step, and set a maximum time for an entitlement withdrawal to take effect. The pilot should test three outcomes.

1. A user with the required entitlement can sign in through their home organization and access the protected resource.
2. The hosting service denies access when the required entitlement is missing.
3. The hosting service denies new requests within the agreed time after the entitlement is withdrawn.

WGISS should record the access decisions, the time required for withdrawal to take effect, and any manual steps or changes each agency needed. The results can help WGISS decide whether to repeat the workflow with another provider or extend it to an automated processing job.

## 5.2 Future Best Practices?
### 5.2.1 Reusable Federation Capabilities and Future Directions
The EOEPCA+ and DLR integration cases show how established research-and-education federation infrastructure can be tied into EO services, even when the architectural handover points differ. The core themes remain the same: protocol compatibility, building trust, agreeing on identity attributes, and making operational ownership explicit.

Work done at the implementation level can serve as grounded guidance for other EO operators who run into similar integration needs. In the EOEPCA+ setup, the common IAM layer becomes a repeatable integration point for federation, while each EO environment still keeps authority over access to its own resources.

### 5.2.2 OpenID Federation as a Potential Future Direction
OpenID Federation could offer a complementary way to set up trust relationships among independently run OIDC-based identity systems.

That option could matter for EO settings where multiple organizations run their own IAM services and want to connect them without depending only on one-off, bilateral OIDC arrangements.

Even so, whether it fits the scenarios described here remains an open question. Interoperability with established research and education federations, governance of the trust layer, and support for cross-platform authentication flows would all need closer review.

Even if trust establishment is handled this way, OpenID Federation does not by itself provide a common authorization model for EO resources. Other pieces would still remain for the participating EO environments to solve, including entitlement exchange, delegated access, and local policy enforcement.

Lessons from EOEPCA+, DLR, and related EO integration work can help pinpoint where shared guidance is missing and where further standardization would be useful.
