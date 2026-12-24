# Paper_Constellation

**Event:** IEEE Cybersec v2 | **Category:** OSINT | **Difficulty:** Easy

## Challenge description

A fictional organization signed a contract with a vendor before the vendor changed its domain name. The website archive, DNS export and tender records contain similar names from different periods.

Find the serial number of the certificate that was valid when contract T-417 was awarded, for the domain approved in that contract (not the current marketing domain).
Flag format:  Z{32 lowercase hex characters}

The challenge also stated that the flag is the first 32 hex characters of the SHA-256 hash of the serial, with the serial in uppercase.

## Files given

tender.html, archive.json, ct.json and dns-zone.txt, plus an index.html that links to them.

<img width="818" height="393" alt="image" src="https://github.com/user-attachments/assets/f64b1d9a-227a-4ea4-9f8f-eab1d0cab0f4" />

## Solution

### Step 1: tender.html

Opening tender.html shows this:

<img width="778" height="187" alt="image" src="https://github.com/user-attachments/assets/dc153275-ca93-42b8-846c-3244e5ea0a18" />

T-417 is the contract we want. Its registry is **REG-235138** and it was awarded on **2024-06-17**. This date is the key to the challenge.

### Step 2: archive.json

<img width="381" height="294" alt="image" src="https://github.com/user-attachments/assets/e336bbf4-4ae1-4b44-b6d0-6bf820084bfd" />

archive.json gives us 3 archive records with 3 different dates. We need the records with the same registry ID as T-417, so the record with "service_domain": lookalike.vendor.test" is a decoy. It belongs to a different registry, REG-000999.

The registry of T-417 in `tender.html` is REG-235138, which matches exactly these two records in `archive.json`:


  {
    "date": "2024-03-01",
    "registry": "REG-235138",
    "service_domain": "settle-f486a4.vendor.test"}
  {
    "date": "2025-01-01",
    "registry": "REG-235138",
    "service_domain": "new.vendor.test"}
    

T-417 was awarded on 2024-06-17, and the `new.vendor.test` record is dated 2025-01-01, after the award date, so it can't be the approved domain. That leaves settle-f486a4.vendor.test, whose record is dated 2024-03-01.

### Step 3: ct.json

Now we get to `ct.json`, which has 103 certificate records with their host names and serial numbers. We know the approved domain for T-417 is settle-f486a4.vendor.test, so we search for that host in `ct.json`. It gives us 2 records:


host:      settle-f486a4.vendor.test
notBefore: 2024-01-01
notAfter:  2024-12-31
serial:    8559240DD9363FA2E6A7B88777B0F2E6

host:      settle-f486a4.vendor.test
notBefore: 2025-01-01
notAfter:  2025-12-31
serial:    4FA1D3B5BCD0494071997FEC7C34DECC


The test is that the award date must fall inside the validity window: notBefore <= 2024-06-17 <= notAfter. Only the first certificate passes. The second one starts in 2025, after the award date, so it is a decoy.

The serial we want is:

8559240DD9363FA2E6A7B88777B0F2E6

### Step 4: hashing the serial

The challenge says the flag is a hash of the serial. SHA-256 gives 64 hex characters, so we keep only the first 32. Hashing the uppercase serial (as plain text, with no spaces or newline) with an online hasher and keeping the first 32 characters gives:

## Flag
Z{1f603dbfd7c3aaa8dceb6c706b6377a8}

which is our flag !!!
