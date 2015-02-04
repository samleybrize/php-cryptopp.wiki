# Authenticated encryption schemes

An **authenticated cipher mode of operation** is a [cipher mode of operation](CipherMode) which simultaneously provides confidentiality, integrity, and authenticity assurances on the data. Decryption is combined in single step with integrity validation. It's like using a block cipher with a [MAC algorithm](MAC).

## Usage

Authenticated cipher mode classes implements the `Cryptopp\AuthenticatedSymmetricCipherInterface` interface.

```php
$o = new Cryptopp\AuthenticatedSymmetricCipherGcm(new Cryptopp\BlockCipherAes());

// returns the name of the cipher
$o->getName();

// returns the block size
$o->getBlockSize();

// returns the MAC tag size
$o->getDigestSize();

// indicates if a given key length is valid
$o->isValidKeyLength(10);

// indicates if a given initialization vector length is valid
$o->isValidIvLength(10);
```

### Encrypt/decrypt data

The encryption/decryption process is the same as a [cipher mode of operation](CipherMode).

### Retrieving the MAC tag

An authenticated cipher mode produces a MAC tag. The purpose of the MAC tag is to provide integrity and authenticity assurance.
When you decrypt data, you compare the MAC tag produced during the decryption process with the one produced during the encryption process. It the two are different, your data integrity may be compromised. Generally, the MAC tag is distributed with encrypted data and initialization vector.

To retrieve the produced MAC tag, use the `finalizeEncryption()` and `finalizeDecryption()` methods.

```php
$o = new Cryptopp\AuthenticatedSymmetricCipherGcm(new Cryptopp\BlockCipherAes());
$o->setKey("...");
$o->setIv("...");

$o->encrypt("...");
$o->encrypt("...");
$macTag = $o->finalizeEncryption();

$o->decrypt("...");
$o->decrypt("...");
$macTag = $o->finalizeDecryption();
```

When you decrypt data, you have to verify that the MAC tag is identical to the one you received with encrypted data. **Don't use the `==` operator**! Use the `hash_equals()` PHP function instead.

```php
$macTag1 = "...";

$macTag2 = $o->finalizeDecryption();

// Don't do this
if ($macTag1 == $macTag2) {
    // ...
}

// Do this!
if (hash_equals($macTag1, $macTag2)) {
    // MAC tags are identical
}
```

`hash_equals()` is a PHP function that comes with PHP 5.6. `php-cryptopp` make it available for older versions.

### Additional authenticated data

Additionally to the data to encrypt/decrypt, you can add data that will be authenticated but not encrypted. Such data is used to produce the MAC tag but is not part of the cipher text.
Additional authenticated data must be added before any encryption/decryption operation.

```php
$o = new Cryptopp\AuthenticatedSymmetricCipherGcm(new Cryptopp\BlockCipherAes());
$o->setKey("...");
$o->setIv("...");

$o->addEncryptionAdditionalData("data to authenticate");
$ciphertext = $o->encrypt("data to encrypt");
$macTag     = $o->finalizeEncryption();

// for decryption, additional authenticated data has to be identical to those passed in the encryption process
// if not, the produced MAC tag will be different
$o->addDecryptionAdditionalData("data to authenticate");
$ciphertext = $o->decrypt($ciphertext);
$macTag     = $o->finalizeDecryption();
```

### Use a filter for ease of use

To simplify the encryption/decryption process, use the `Cryptopp\AuthenticatedSymmetricTransformationFilter` class. This class pad/unpad data and verify the MAC tag automatically. The `encryptString()` and `decryptString()` methods accepts the whole data to encrypt/decrypt and calls the cipher's `restart()` method automatically. Later, this class will permit to process data from an input object (from a file, a socket, ...).

The cipher text returned by `encryptString()` include the MAC tag at the end. Also, the data to pass to `decryptString` must include the MAC tag at the end.

When decrypt data, if the MAC tag validation fail, a `Cryptopp\CryptoppMacVerificationFailedException` is thrown;

The constructor accepts an instance of `Cryptopp\SymmetricTransformationInterface` (like a cipher mode), and a padding scheme as an optional second parameter. If the padding scheme is omited, *PKCS#7* is assumed.

```php
$cipher = new Cryptopp\AuthenticatedSymmetricCipherGcm(new Cryptopp\BlockCipherAes());
$filter = new Cryptopp\AuthenticatedSymmetricTransformationFilter($cipher);

$cipher->setKey("...");
$cipher->setIv("...");

$ciphertext = $filter->encryptString("data to encrypt", "additional authenticated data");

try {
    $plaintext  = $filter->decryptString($ciphertext, "additional authenticated data");
} catch (Cryptopp\CryptoppMacVerificationFailedException $e) {
    // invalid MAC tag
}
```

## Extending

Extending an authenticated cipher mode class is possible to add some methods, but existing methods **are not overwritable**. Also, you are required to call the parent constructor.

```php
class MyGcm extends Cryptopp\AuthenticatedSymmetricCipherGcm
{
    public function __construct(Cryptopp\BlockCipherInterface $cipher)
    {
        parent::__construct($cipher);
    }

    public function myMethod()
    {
        // ...
    }
}

$o = new MyGcm(new Cryptopp\BlockCipherAes());
```

## Create an authenticated cipher mode

You can create your own authenticated cipher mode class by implementing the `Cryptopp\AuthenticatedSymmetricCipherInterface` interface. The following methods are required :

| Method signature                     | Descritption |
|--------------------------------------|--------------|
| `getName()`                          | Returns the cipher name |
| `getBlockSize()`                     | Returns the block size (in bytes) |
| `getDigestSize()`                    | Returns the size of the generated authentication tag (in bytes) |
| `encrypt($data)`                     | Encrypts data |
| `decrypt($data)`                     | Decrypts data |
| `addEncryptionAdditionalData($data)` | Adds additional authenticated data (AAD) to encryption MAC calculation |
| `addDecryptionAdditionalData($data)` | Adds additional authenticated data (AAD) to decryption MAC calculation |
| `finalizeEncryption()`               | Finalize encryption and return the MAC tag |
| `finalizeDecryption()`               | Finalize decryption and return the MAC tag |
| `restart()`                          | Resets encryption/decryption state |
| `setKey($key)`                       | Sets the key |
| `setIv($iv)`                         | Sets the initialization vector |
| `getKey()`                           | Returns the key |
| `getIv()`                            | Returns the initialization vector |
| `isValidKeyLength($length)`          | Indicates if a given key length is valid for this algorithm |
| `isValidIvLength($length)`           | Indicates if a given initialization vector length is valid for this algorithm |

## Authenticated cipher mode classes

### GCM

**Galois/Counter Mode** (GCM) is a mode of operation for symmetric key cryptographic block ciphers that has been widely adopted because of its efficiency and performance.
This is the recommended authenticated mode of operation.

Requires a 128 bits block cipher such as AES.

  * **Class :** `Cryptopp\AuthenticatedSymetricCipherGcm`
  * **Key size :** Key length of the underlying cipher
  * **IV size :** 1 to 2^64 bits (2 305 843 009 213 693 952 bytes). Recommended size is 96 bits (12 bytes).
  * **AAD size :** at most 2^64 bits (2 305 843 009 213 693 952 bytes)
  * **Plain text size :** at most 2^39 - 256 bits (68 719 476 704 bytes)
  * **MAC tag size :** 128 bits (16 bytes)
  * **Data padding required :** No

### EAX

EAX mode is a mode of operation for cryptographic block ciphers. The block cipher primitive is used in *CTR* mode for encryption and as *OMAC* for authentication.

  * **Class :** `Cryptopp\AuthenticatedSymetricCipherEax`
  * **Key size :** Key length of the underlying cipher
  * **IV size :** any
  * **AAD size :** any
  * **Plain text size :** any
  * **MAC tag size :** Block size of the cipher (eg: 16 bytes for AES)
  * **Data padding required :** No

### CCM

**Counter with CBC-MAC** mode (CCM) is a mode of operation for cryptographic block ciphers.

Requires a 128 bits block cipher such as AES.

  * **Class :** `Cryptopp\AuthenticatedSymetricCipherCcm`
  * **Key size :** Key length of the underlying cipher
  * **IV size :** 7, 8, 9, 10, 11, 12 or 13 bytes
  * **AAD size :** at most 2^64 - 1 bits
  * **Plain text size :** at most 2^64 - 1 bits
  * **MAC tag size :** 4, 6, 8, 10, 12, 14 or 16 bytes
  * **Data padding required :** No

CCM mode has some particularities : the MAC tag size and the need to specify data lengths.

The MAC tag size is 16 bytes by default, but you can specify one of the other supported sizes (see above) with the `setDigestSize()` method.
Modifying this size does not truncate the resulting tag but modify the way it is computed, so you have to set the same size at decryption time.

```php
$o = Cryptopp\AuthenticatedSymetricCipherCcm(new Cryptopp\BlockCipherAes());
$o->setKey("...");
$o->setIv("...");

echo $o->encrypt("123456"); // output "aaaaaaaaaaaaaaaa"

$o->setDigestSize(12);
echo $o->encrypt("123456"); // output "bbbbbbbbbbbb"

```

CCM mode requires that data lengths are known in advance. You can specify it with the `specifyDataSize()` method.
The first param is the data length, the second param is the additional authenticated data length. One or the other can be equal to 0.
If you don't encrypt/decrypt the exact amount of bytes you have specified, a `Cryptopp\CryptoppException` exception is thrown.

```php
$o = Cryptopp\AuthenticatedSymetricCipherCcm(new Cryptopp\BlockCipherAes());
$o->setKey("...");
$o->setIv("...");

$o->specifyDataSize(9, 0);
$o->encrypt("123456789");
$o->finalizeEncryption();

$o->specifyDataSize(9, 3);
$o->addEncryptionAdditionalData("123");
$o->encrypt("123456789");
$o->finalizeEncryption();
```
