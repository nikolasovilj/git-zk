# `git-zk`

**Privacy-preserving, Sybil-resistant human attribution for Git commits using government-issued electronic identities (eIDs) and zero-knowledge proofs.**

Goals:
1. mitigate AI driven identity theft attacks on developers
1. stop AI driven Sybil attacks on open-source software repositories
1. integrate well with [`gittuf`](https://gittuf.dev) and remain [forge agnostic](https://www.google.com/search?q=forge+agnostic)
1. eventually provide signals0metrics that could be used by [OpenSSF Scorecard](https://scorecard.dev/) and [GUAC](https://guac.sh)
1. gradually introduce better support for other non-eIDAS QTSP-like providers (US, Asia, Africa, ...)
 
How to achieve those goals?  

By providing only one proof - that a signed commit was done by a human person in a possesion of eID (no more information).

![git-zk - Editorial Illustration](.\assets\git-zk-editorial-illustration.jpg)


