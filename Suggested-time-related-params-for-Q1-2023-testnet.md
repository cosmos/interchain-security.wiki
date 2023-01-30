See [params.md](https://github.com/cosmos/interchain-security/blob/main/docs/params.md#time-based-parameters) for general info on ICS params.

## Test timeout scenarios

The test-net will validate the behavior of 3 timeout related scenarios:
- Test the `init_timeout_period` (the consumer-addition proposal passes, but no validators ever start the chain)
- Test the `vsc_timeout_period` (the relayer stops after a few VSCPackets are relayed)
- Test the `ccv_timeout_period` (the relayer stops but is started again before hitting the `vsc_timeout_period`) 

Note: Suggested params for validating scenarios like a "jailing attack" will be communicated elsewhere.

## Suggested time based params for each scenario

### Triggering InitTimeoutPeriod

- `ProviderUnbondingPeriod`: 2 days or default
- `ConsumerUnbondingPeriod`: 1 day or default
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)
- `CCVTimeoutPeriod`: 1 day or default
- `InitTimeoutPeriod`: 1 hour, this timeout will trigger if relayers are stopped during CCV channel initialization
- `VscTimeoutPeriod`: 1 day or default
- ... other params can be default

### Triggering VscTimeoutPeriod
- `ProviderUnbondingPeriod`: 2 days or default
- `ConsumerUnbondingPeriod`: 1 day or default
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)
- `CCVTimeoutPeriod`: 1 day or default
- `InitTimeoutPeriod`: 1 day or default
- `VscTimeoutPeriod`: 1 hour, this timeout will trigger since value is less than `ConsumerUnbondingPeriod` and other timeouts. No need to stop relayers
- ... other params can be default

### Triggering CCVTimeoutPeriod
- `ProviderUnbondingPeriod`: 2 days or default
- `ConsumerUnbondingPeriod`: 1 day or default
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)n
- `CCVTimeoutPeriod`: 1 hour, this timeout will trigger if relayers are stopped after channel initialization has completed
- `InitTimeoutPeriod`: 1 day or default
- `VscTimeoutPeriod`: 1 day or default
- ... other params can be default