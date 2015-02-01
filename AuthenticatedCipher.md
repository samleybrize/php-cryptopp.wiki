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

Todo