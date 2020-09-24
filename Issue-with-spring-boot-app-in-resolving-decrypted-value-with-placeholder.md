I have spring boot application and I am loading secret property file from different file location kept at project location _.secrets_.

And I am instantiating a bean in application-context.xml which has placeholder for a ${token} as property and this token is inside a encrypted.properties file kept inside .secrets folder.

The value get picked up from that file as ENC(abcabsdasdjgha) rather than decrypted version of it. 