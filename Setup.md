## Installation

To use the Meta Names SDK in your project, you can install it via npm or yarn:

```sh
npm install @metanames/sdk
# or
yarn add @metanames/sdk
```

## Usage

To use the Meta Names SDK in your project, you can import it like this:

```javascript
import { MetaNamesSdk } from '@metanames/sdk'

const metaNamesSdk = new MetaNamesSdk()
```

### Mint a domain

To register a new domain name on the Meta Names, you can use the `domainRepository.mint` method:


```javascript
const domain = 'example.meta';
const ownerAddress = '0x1234567890abcdef';

const transactionResult = await metaNamesSdk.domainRepository.mint({
  domain,
  to: ownerAddress
})
console.log(`Domain registration submitted: ${transactionResult}`);
```