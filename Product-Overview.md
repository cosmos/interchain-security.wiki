## Why are we building Interchain Security?

We build Interchain Security towards fulfilling Informal's Vision of _creating a secure, sustainable and scalable Interchain serviced by the Cosmos Hub_. Our contribution is twofold:

- It enables chains to borrow security from more established chains (e.g., Cosmos Hub), in order to boost their own security, i.e., increase the cost of attacking their networks.
- It enables hub minimalism, which entails keeping a hub in the Cosmos network (e.g., the Cosmos Hub) as simple as possible, with as few features as possible in order to decrease the attack surface.

## What functionality is currently implemented in Interchain Security?

Interchain Security is a feature that allow a _provider chain_ (e.g., the Cosmos Hub) to share security with other chains, referred to as _consumer chains_. Informal Systems has been building out Interchain Security v1, which we refer to as _Replicated Security_. With replicated security, consumer chains get the entire security of the provider chain's validator set. This is accomplished by the validator set of the provider chain running each consumer chain's code as well, and being subject to slashing for downtime or double signing.

There are also several other forms of Interchain Security:

- _Opt-in Security_ is exactly the same mechanism as replicated security, but validators on the Cosmos Hub can choose whether or not they want to validate a given consumer chain.
- Layered (or Mesh) Security is the ability for a consumer chain to get security from multiple providers

See this [blog post](https://informal.systems/blog/replicated-vs-mesh-security) for more details on the different versions of Interchain Security.

## How is Interchain Security implemented?

- **Specification:** Interchain Security is an IBC application and, thus, it is specified as an Interchain Standard, see [ICS-28](https://github.com/cosmos/ibc/blob/main/spec/app/ics-028-cross-chain-validation/README.md).

- **Architecture:** We use Architecture Decision Records (ADRs) to track major decisions on how the Interchain Security software is evolving. See [here](https://github.com/cosmos/interchain-security/tree/main/docs/architecture#table-of-contents) all our ADRs.

- **QA:** The overview of the quality assurance process necessary for the release of Interchain Security can be found [here](https://github.com/cosmos/interchain-security/blob/main/docs/quality_assurance.md).

## Tech debt

TBA

## Planned work

- Project board: https://github.com/orgs/cosmos/projects/25.
- Specification work: https://github.com/orgs/cosmos/projects/25/views/10

## Onboarding material

- If you want to start a consumer chain, checkout the [consumer chain guide](TBA). 
- For an overview of the Interchain Security protocol, see the [Overview and Basic Concepts](https://github.com/cosmos/ibc/blob/main/spec/app/ics-028-cross-chain-validation/overview_and_basic_concepts.md) section of the specification.
- If you are an Informal employee, [here](https://github.com/informalsystems/protocol-design/blob/main/knowledge-base/ibc.md) you can find a list of IBC onboarding materials. 

## Contact information

- Product owner: Jehan Tremback [@jtremback](https://github.com/jtremback).
- For general inquiries with Informal: Please get in touch with us at <hello@informal.systems>.