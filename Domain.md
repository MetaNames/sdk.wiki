The `domain` resource in the Meta Names SDK allows you to interact with domain-related functionalities, such as minting new domains and finding domain information.

## Register a Domain

Minting a domain involves registering a new domain in the Meta Names system. You can also specify a parent domain during the registration. Here's how you can use the `register` function to achieve this:

Register a new domain without a parent:

```javascript
const transactionResult = await metaNamesSdk.domainRepository.register({
  domain: 'randomName',
  to: 'recipientAddress',
});
console.log(`Domain registration submitted: ${transactionResult}`);
```

Register a new domain with a parent domain:

```javascript
const transactionResult = await metaNamesSdk.domainRepository.register({
  domain: 'subname',
  to: 'recipientAddress',
  parentDomain: 'parentDomainName',
});
console.log(`Domain registration submitted: ${transactionResult}`);
```

Replace `'randomName'`, `'recipientAddress'`, and `'parentDomainName'` with actual values.

## Finding Domain Information

You can use the `find` function to retrieve information about a specific domain:

```javascript
const data = await metaNamesSdk.domainRepository.find('domainName');
console.log(`Domain data: ${data}`);
```

Replace `'domainName'` with the domain name you want to find information for.