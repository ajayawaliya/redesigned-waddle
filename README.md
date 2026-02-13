# redesigned-waddle
import java.security.*;

public class Ed25519Example {

    public static void main(String[] args) throws Exception {

        KeyPairGenerator kpg = KeyPairGenerator.getInstance("Ed25519");
        KeyPair kp = kpg.generateKeyPair();

        System.out.println("Public Key: " + kp.getPublic());
        System.out.println("Private Key: " + kp.getPrivate());
    }
}
