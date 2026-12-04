When an order carries an email or an email hash, Falcon keeps a record of that shopper with details from the order, such as the email, name and address. On the shopper record the email is stored only in encrypted form (AES-256-GCM), and Falcon finds a returning shopper by keyed hashes of it rather than by the address itself. The saved record of each request leaves the raw email out.

Falcon uses the shopper record to:

- recognise the same shopper on a later order, so frequency limits apply to the shopper rather than to each order;
- apply advertisers' [suppression lists](/advertisers/suppression-lists/overview), which stop an advertiser's campaigns from showing to its existing customers.

Falcon also uses the data it collects to train its offer recommendation model, which decides which offers to show.

Shoppers in the EU and UK are handled differently. Falcon removes their identifying fields (email, phone, customer id, name, address, postal codes and any hashes) as soon as the request arrives, before anything is processed or stored, so no shopper record is kept for them.
