### Compile smart contracts to artifacts
```shell
yarn hardhat compile
```
Compiled artifacts will be saved in the `artifacts/` directory

### Delete artifacts
```shell
yarn hardhat clean
```
Clear cache and delete artifacts in `artifacts/` directory

### Test smart contract
```shell
yarn hardhat test
```
or
```shell
yarn hardhat test --parallel
```
Verify smart contracts before deployment