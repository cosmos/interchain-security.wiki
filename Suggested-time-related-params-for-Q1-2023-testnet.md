See [params.md](https://github.com/cosmos/interchain-security/blob/main/docs/params.md#time-based-parameters) for general info on ICS params.

## Test timeout scenarios

The testnet will validate the behavior of 3 timeout related scenarios:
- Test the `init_timeout_period` 
- Test the `vsc_timeout_period` 
- Test the `ccv_timeout_period` 

Note: Suggested params for validating scenarios like a "jailing attack" will be communicated elsewhere.

## Suggested time based params for each scenario

### Triggering InitTimeoutPeriod

- `ProviderUnbondingPeriod`: 2 days
- `ConsumerUnbondingPeriod`: 1 day
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)
- `CCVTimeoutPeriod`: 1 day 
- `InitTimeoutPeriod`: 1 hour, this timeout will trigger if channel initialization is not completed in 1 hour 
- `VscTimeoutPeriod`: 2 days 
- ... other params can be whatever

### Triggering VscTimeoutPeriod
- `ProviderUnbondingPeriod`: 2 days 
- `ConsumerUnbondingPeriod`: 1 day 
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)
- `CCVTimeoutPeriod`: 1 day 
- `InitTimeoutPeriod`: 1 day 
- `VscTimeoutPeriod`: 1 hour, this timeout will trigger since value is less than `ConsumerUnbondingPeriod` and other timeouts. No need to stop relayers
- ... other params can be whatever

### Triggering CCVTimeoutPeriod
- `ProviderUnbondingPeriod`: 2 days 
- `ConsumerUnbondingPeriod`: 1 day 
- `TrustingPeriodFraction`: [default](https://github.com/cosmos/interchain-security/blob/e6e26f38bdbcca5169b28fc9a261570ddaa8adf8/x/ccv/provider/types/params.go#L22)
- `CCVTimeoutPeriod`: 1 hour, this timeout will trigger if relayers are stopped after channel initialization has completed
- `InitTimeoutPeriod`: 1 day 
- `VscTimeoutPeriod`: 2 days 
- ... other params can be whatever