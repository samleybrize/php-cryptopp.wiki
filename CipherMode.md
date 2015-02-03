# Cipher mode of operations

A **mode of operation** is an algorithm that uses a [block cipher](BlockCipher). A **block cipher** by itself is only suitable for the secure cryptographic transformation (encryption or decryption) of one fixed-length block. A mode of operation describes how to repeatedly apply a cipher's single-block operation to securely transform amounts of data larger than a block.

## Usage

Cipher mode of operation classes implements the `Cryptopp\SymmetricModeInterface` interface.

```php
$o = new Cryptopp\SymmetricModeCbc(new Cryptopp\BlockCipherAes());

// returns the name of the cipher
$o->getName();

// returns the block size
$o->getBlockSize();

// indicates if a given key length is valid
$o->isValidKeyLength(10);

// indicates if a given initialization vector length is valid
$o->isValidIvLength(10);
```

### Encrypt/decrypt data

A cipher mode uses a block cipher and operates on top of it. In addition to the cipher key, it needs an *initialization vector* (shortened *IV*), which is more or less a second key. The main difference between the key and the initialization vector is that the key **has to be kept secret**, whereas the initialization vector does not need to. Also, the initialization vector must be used **once and only once** with a given key (a key/initialization vector association must not be used twice, never).

```php
$o = new Cryptopp\SymmetricModeCbc(new Cryptopp\BlockCipherAes());
$o->setKey("your secret key");
$o->setIv("your initialization vector");

$ciphertext = $o->encrypt("data to encrypt");

$plaintext = $o->decrypt($ciphertext);
```

The encryption/decryption process is incremental. If you encrypt the same string twice without a call to the `restart()` method, the resulting ciphertext (the encrypted data) will be different. Note that **each** encryption/decryption operation must be performed on aligned data (see below).

```php
// the following example is equivalent to the previous one
$ciphertext2  = $o->encrypt("data");
$ciphertext2 .= $o->encrypt(" to ");
$ciphertext2 .= $o->encrypt("encr");
$ciphertext2 .= $o->encrypt("ypt");

// without a call to restart, the resulting ciphertext will be different
$ciphertext3 = $o->encrypt("data to encrypt");

// when you call restart(), the state is resetted
// $ciphertext4 == $ciphertext2
$o->restart();
$ciphertext4 = $o->encrypt("data to encrypt");
```

### Data alignment

As said in the [block cipher page](BlockCipher), a block cipher operates in fixed-length blocks of data. It means that you have to encrypt/decrypt data whose length is a multiple of the cipher block size. If your data does not meet this criteria (which is far from uncommon) you'll have to align it. *Padding objects* are here to help you to align your data. The most common padding scheme is the **PKCS#7** padding scheme.

```php
$cipher      = new Cryptopp\SymmetricModeCbc(new Cryptopp\BlockCipherAes());
$padding     = new Cryptopp\PaddingPkcs7();

$data        = "data that is not aligned with the cipher block size";
$alignedData = $padding->pad($data, $cipher->getBlockSize());

$ciphertext  = $cipher->encrypt($alignedData);

// when decrypting data, you have to unpad the decrypted data
$plaintext   = $cipher->decrypt($ciphertext);
$plaintext   = $padding->unpad($plaintext, $cipher->getBlockSize());
```

If you plan to encrypt your data in several chunks, you must pad only the last chunk.

```php
$cipher      = new Cryptopp\SymmetricModeCbc(new Cryptopp\BlockCipherAes());
$padding     = new Cryptopp\PaddingPkcs7();

// let's say that the block size is 4 bytes
$ciphertext1 = $cipher->encrypt("1234");
$ciphertext2 = $cipher->encrypt("5678");
$ciphertext3 = $cipher->encrypt(
    $padding->pad("90", 4)
);

$plaintext1  = $cipher->decrypt($ciphertext1);
$plaintext2  = $cipher->decrypt($ciphertext2);
$plaintext3  = $cipher->decrypt($ciphertext3);
$plaintext3  = $pad->unpad($plaintext3, 4);
$plaintext   = $plaintext1 . $plaintext2 . $plaintext3;
```

Note that some mode of operations does not require to pad data. Such mode, like the *CTR* mode, turn a *block cipher* into a *stream cipher* that can process any data length.

### Use a filter for ease of use

To simplify the encryption/decryption process, use the `Cryptopp\SymmetricTransformationFilter` class. This class pad/unpad data automatically. The `encryptString()` and `decryptString()` methods accepts the whole data to encrypt/decrypt and calls the cipher's `restart()` method automatically. Later, this class will permit to process data from an input object (from a file, a socket, ...).

The constructor accepts an instance of `Cryptopp\SymmetricTransformationInterface` (like a cipher mode), and a padding scheme as an optional second parameter. If the padding scheme is omited, *PKCS#7* is assumed.

```php
$cipher = new Cryptopp\SymmetricModeCbc(new Cryptopp\BlockCipherAes());
$filter = new Cryptopp\SymmetricTransformationFilter($cipher);

$cipher->setKey("...");
$cipher->setIv("...");

$ciphertext = $filter->encryptString("data that doesn't need to be aligned");

$plaintext  = $filter->decryptString($ciphertext);
```

## Extending

Extending a cipher mode of operation class is possible to add some methods, but existing methods **are not overwritable**. Also, you are required to call the parent constructor.

```php
class MyCbc extends Cryptopp\SymmetricModeCbc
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

$o = new MyCbc(new Cryptopp\BlockCipherAes());
```

## Create a cipher mode class

You can create your own cipher mode of operation class by implementing the `Cryptopp\SymmetricModeInterface` interface. The following methods are required :

| Method signature            | Descritption |
|-----------------------------|--------------|
| `getName()`                 | Returns the cipher name |
| `getBlockSize()`            | Returns the block size (in bytes) |
| `encrypt($data)`            | Encrypts data |
| `decrypt($data)`            | Decrypts data |
| `restart()`                 | Resets encryption/decryption state |
| `setKey($key)`              | Sets the key |
| `setIv($iv)`                | Sets the initialization vector |
| `getKey()`                  | Returns the key |
| `getIv()`                   | Returns the initialization vector |
| `isValidKeyLength($length)` | Indicates if a given key length is valid for this algorithm |
| `isValidIvLength($length)`  | Indicates if a given initialization vector length is valid for this algorithm |

## Cipher mode classes

### ECB

The simplest of the encryption modes is the **electronic codebook** (ECB) mode. The message is divided into blocks, and each block is encrypted separately.

  * **Class :** `Cryptopp\SymmetricModeEcb`
  * **IV size :** 0
  * **Data padding required :** Yes

### CBC

**Cipher-block chaining** (CBC) mode of operation.

  * **Class :** `Cryptopp\SymmetricModeCbc`
  * **IV size :** Block size of the underlying cipher (eg: 16 bytes for AES)
  * **Data padding required :** Yes

### CFB

The **cipher feedback** (CFB) mode, a close relative of *CBC*, makes a block cipher into a self-synchronizing stream cipher.

  * **Class :** `Cryptopp\SymmetricModeCfb`
  * **IV size :** Block size of the underlying cipher (eg: 16 bytes for AES)
  * **Data padding required :** No

### OFB

The **output feedback** (OFB) mode makes a block cipher into a synchronous stream cipher.

  * **Class :** `Cryptopp\SymmetricModeOfb`
  * **IV size :** Block size of the underlying cipher (eg: 16 bytes for AES)
  * **Data padding required :** No

### CTR

Like *OFB*, **counter** (CTR) mode turns a block cipher into a stream cipher. It generates the next keystream block by encrypting successive values of a "counter".
This is generally the recommended mode of operation.

  * **Class :** `Cryptopp\SymmetricModeCtr`
  * **IV size :** Block size of the underlying cipher (eg: 16 bytes for AES)
  * **Data padding required :** No
