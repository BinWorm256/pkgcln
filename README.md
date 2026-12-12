What is a "pkg"?
In Xebero Linux, a "pkg" (within the PKGLANG framework) is a plain-text file that instructs PKGLANG (and zypper) which packages to install. Its purpose is to make configurations replicable and easy to deploy. A "pkg" can execute Bash scripts—for tasks such as downloading configurations or compiling packages—among other functions.
PKGCLN is the only official repository for PKGLANG; it is a Xebero utility designed to automatically download (though not install) .pkg files.
A Xebero "pkg" is not the same as a BSD "pkg"; while they share the same name, they serve entirely different purposes.
