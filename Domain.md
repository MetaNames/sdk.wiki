The `domain` resource in the Meta Names SDK allows you to interact with domain-related functionalities, such as minting new domains and finding domain information.

## Minting a Domain

Minting a domain involves registering a new domain in the Meta Names system. You can also specify a parent domain during minting. Here's how you can use the `mint` function to achieve this:

### Mint

Mint a new domain without a parent:

```javascript
const transactionResult = await metaNamesSdk.domainRepository.mint({
  domain: 'randomName',
  to: 'recipientAddress',
});
console.log(`Domain registration submitted: ${transactionResult}`);
```

Mint a new domain with a parent domain:

```javascript
const transactionResult = await metaNamesSdk.domainRepository.mint({
  domain: 'subname',
  to: 'recipientAddress',
  parentDomain: 'parentDomainName',
});
console.log(`Domain registration submitted: ${transactionResult}`);
```

Replace `'randomName'`, `'recipientAddress'`, and `'parentDomainName'` with actual values.

## Finding Domain Information

You can use the `find` function to retrieve information about a specific domain:

### Find Domain

```javascript
const data = await metaNamesSdk.domainRepository.find('domainName');
console.log(`Domain data: ${data}`);
```

Replace `'domainName'` with the name of the domain you want to find information for.

## Example Usage

Here's an example of how you can use these functionalities together:

```javascript
const recipientAddress = '00373c638301757103857abde3929057103fcda173';

// Mint a new domain with a parent domain
const mintTransactionResult = await metaNamesSdk.domainRepository.mint({
  domain: 'subname',
  to: recipientAddress,
  parentDomain: 'parentDomainName',
});
console.log(`Domain registration submitted: ${mintTransactionResult}`);

// Find domain information
const domainData = await metaNamesSdk.domainRepository.find('domainName');
console.log(`Domain data: ${domainData}`);
```

Replace `'00373c638301757103857abde3929057103fcda173'`, `'subname'`, and `'parentDomainName'` with your actual values.

Remember to replace `'metaNamesSdk'` with the appropriate variable representing your Meta Names SDK instance.

## Conclusion

The Meta Names SDK's `domain` resource allows you to easily mint new domains and retrieve domain information. By following the provided examples, you can seamlessly integrate these actions into your applications.