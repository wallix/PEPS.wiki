In our view, being an IMAP server should not be part of the core of Peps.

Instead, the IMAP service can be a client of the Peps [[API & Developer Manual]]. This may for instance be implemented as a Dovecot backend, or by adapting [Hoodiecrow IMAP server](http://andris9.github.io/hoodiecrow/).