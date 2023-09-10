The `domain record` resource in the Meta Names SDK allows you to manage domain records associated with a domain. A domain record contains information such as class and data, which can be utilized for various purposes.

## Domain Record Fields

A domain record has the following fields:

- `class`: The class of the record, chosen from a predefined list of possibilities.
- `data`: The data associated with the record, which can be a string or a buffer, depending on the record class.

### Available Record Classes

The following classes are available for domain records:

- Bio
- Discord
- Twitter
- Uri
- Wallet
- Avatar

## Minting a Domain Record

Minting a domain record involves creating a new record associated with a domain. You need to provide the `class` and `data` fields for the new record. Here's how you can use the `mint` function to achieve this:

```javascript
const transactionResult = await domain.recordRepository.create({
  class: RecordClassEnum.Wallet,
  data: 'data'
});
console.log(`Domain record mint submitted: ${transactionResult}`);
```

Replace `'RecordClassEnum.Wallet'` with the desired record class and `'data'` with the appropriate data for the record.

## Updating a Domain Record

To update an existing domain record, you can use the `update` function. Please note that the record must already exist for the update to be successful. Here's how you can use the `update` function:

```javascript
const transactionResult = await domain.recordRepository.update({
  class: RecordClassEnum.Wallet,
  data: 'newData'
});
console.log(`Domain record update submitted: ${transactionResult}`);
```

Replace `'RecordClassEnum.Wallet'` with the class of the record you want to update and `'newData'` with the updated data for the record.

## Deleting a Domain Record

Deleting an existing domain record can be achieved using the `delete` function. Just like updating, the record must exist for the deletion to be successful. Here's how you can use the `delete` function:

```javascript
const transactionResult = await domain.recordRepository.delete({
  class: RecordClassEnum.Wallet
});
console.log(`Domain record delete submitted: ${transactionResult}`);
```

Replace `'RecordClassEnum.Wallet'` with the class of the record you want to delete.

## Example Usage

Here's an example of how you can use these functionalities together:

```javascript
// Mint a new domain record
const mintTransactionResult = await domain.recordRepository.mint({
  class: RecordClassEnum.Uri,
  data: 'website'
});
console.log(`Domain record mint submitted: ${mintTransactionResult}`);

// Update the existing domain record
const updateTransactionResult = await domain.recordRepository.update({
  class: RecordClassEnum.Uri,
  data: 'new-website'
});
console.log(`Domain record update submitted: ${updateTransactionResult}`);

// Delete the existing domain record
const deleteTransactionResult = await domain.recordRepository.delete({
  class: RecordClassEnum.Uri
});
console.log(`Domain record delete submitted: ${deleteTransactionResult}`);
```

Replace `'RecordClassEnum.Uri'`, `'website'`, and `'new-website'` with your actual values.