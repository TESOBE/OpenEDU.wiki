Student data is encrypted with 128 bit key AES, using CBC and PKCS5Padding. As this encryption works at the byte level, some things to do with string encoding need to be mentioned.

Students are provided with their keys in base64 format. A example key might look like:

X0qbNBF493IJVa/Bl0ZRXw==

You will need to transform this string into its byte representation. In Java, org.apache.commons.codec.binary.Base64 would be a useful library for this. It's important to note that the base64 encoding used is that specified in RFC 2045 (e.g. '+' '/' are used, and '=' is used for padding.

Encrypted student data retrieved from the API is also encoded as a base64 string. It will also need to be transformed into its byte representation in the same manner as the key was.

By contrast, the resulting unencrypted student data is UTF-8 encoded. So once you have the unencrypted bytes, they should be interpreted as UTF-8.

When unencrypting the data, you will need to provide a initialization vector (IV). This is required for the CBC variety of AES. We have set the IV to be zeros (i.e. 128 bits of zeros). IVs are used to prevent attacks that involve looking at multiple messages encrypted with the same key. This should not cause any security issues as each student key is only ever used to encode a single message (the student data).

Sample Java and Scala code is provided (though neither really handles all error cases well):

Scala code:

    package com.tesobe.openedu.examples
    
    import org.apache.commons.codec.binary.Base64
    import net.liftweb.common.Box
    import javax.crypto.spec.IvParameterSpec
    import javax.crypto.Cipher
    import net.liftweb.common.Failure
    import javax.crypto.spec.SecretKeySpec
    import net.liftweb.util.Helpers.tryo
    
    object DecryptExample {
    
      val base64Key = "X0qbNBF493IJVa/Bl0ZRXw=="
    
      val base64EncryptedData = "xDd98dMHQmoc5cS3k14j1vA1LHvcFGi91aDBc2oZRfg="
    
      def main(args: Array[String]) {
        println("decrypted data: " + decryptBase64StringToUTF8(base64EncryptedData, base64Key))
      }
    
      val ivBytes: Array[Byte] = Array.fill(16)(0)
      val IV = new IvParameterSpec(ivBytes)
    
      def getCipher = {
        Cipher.getInstance("AES/CBC/PKCS5Padding")
      }
    
      def decryptBase64StringToUTF8(encrypedBase64String: String, base64Key: String): Box[String] = {
        val key = Base64.decodeBase64(base64Key)
        val toDecrypt = Base64.decodeBase64(encrypedBase64String)
    
        val decrypted = decrypt(toDecrypt, key)
    
        decrypted.map(new String(_, "UTF-8"))
      }
    
      private def decrypt(toDecrypt: Array[Byte], key: Array[Byte]): Box[Array[Byte]] = {
        val aes = getCipher
    
        if (key.length != 16) {
          Failure("Key length incorrect. Expected 16 bytes, received " + key.length)
        } else {
          val keySpec = new SecretKeySpec(key, "AES")
    
          tryo {
            aes.init(Cipher.DECRYPT_MODE, keySpec, IV)
            aes.doFinal(toDecrypt)
          }
        }
      }
    
    }

Java code: 


    package com.tesobe.openedu.examples;
    import java.io.UnsupportedEncodingException;
    import java.security.InvalidAlgorithmParameterException;
    import java.security.InvalidKeyException;
    import java.security.NoSuchAlgorithmException;

    import javax.crypto.BadPaddingException;
    import javax.crypto.Cipher;
    import javax.crypto.IllegalBlockSizeException;
    import javax.crypto.NoSuchPaddingException;
    import javax.crypto.spec.IvParameterSpec;
    import javax.crypto.spec.SecretKeySpec;

    import org.apache.commons.codec.binary.Base64;

    public class JavaDecryptExample {

	    private static String base64Key = "X0qbNBF493IJVa/Bl0ZRXw==";

	    private static String base64EncryptedData = "xDd98dMHQmoc5cS3k14j1vA1LHvcFGi91aDBc2oZRfg=";

	    public static void main(String[] args) throws UnsupportedEncodingException,
			    InvalidKeyException, NoSuchAlgorithmException,
			    NoSuchPaddingException, InvalidAlgorithmParameterException,
			    IllegalBlockSizeException, BadPaddingException {
		    System.out.println("decrypted data: "
				    + decryptBase64StringToUTF8(base64EncryptedData, base64Key));
	    }

	    private static byte[] ivBytes = new byte[16];
	    private static IvParameterSpec IV = new IvParameterSpec(ivBytes);

	    private static Cipher getCipher() throws NoSuchAlgorithmException,
			    NoSuchPaddingException {
		    return Cipher.getInstance("AES/CBC/PKCS5Padding");
	    }

	    private static String decryptBase64StringToUTF8(
			    String encrypedBase64String, String base64Key)
			    throws UnsupportedEncodingException, InvalidKeyException,
			    NoSuchAlgorithmException, NoSuchPaddingException,
			    InvalidAlgorithmParameterException, IllegalBlockSizeException,
			    BadPaddingException {
		    byte[] key = Base64.decodeBase64(base64Key);
		    byte[] toDecrypt = Base64.decodeBase64(encrypedBase64String);

		    byte[] decrypted = decrypt(toDecrypt, key);

		    return new String(decrypted, "UTF-8");
	    }

	    private static byte[] decrypt(byte[] toDecrypt, byte[] key)
			    throws NoSuchAlgorithmException, NoSuchPaddingException,
			    InvalidKeyException, InvalidAlgorithmParameterException,
			    IllegalBlockSizeException, BadPaddingException {
		    Cipher aes = getCipher();

		    if (key.length != 16) {
			    throw new IllegalArgumentException(
					    "Key length incorrect. Expected 16 bytes, received "
							    + key.length);
		    } else {
			    SecretKeySpec keySpec = new SecretKeySpec(key, "AES");

			    aes.init(Cipher.DECRYPT_MODE, keySpec, IV);
			    return aes.doFinal(toDecrypt);
		    }
	    }

    }