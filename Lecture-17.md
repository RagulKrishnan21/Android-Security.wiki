## Fuzzing

“fuzzing” technique to test the security and vulnerabilities of crypto libraries in Android applications.

The tools used for fuzzing in this lecture include

* OSS-Fuzz: Continuous Fuzzing Service for Open Source Software
* ClusterFuzz: Scalable Fuzzing Infrastructure
* FuzzBench: Fuzzer benchmarking as a service
* which are automated processes used by Google for open-source projects.

Fuzzing involves testing the behavior and vulnerabilities of functions by manipulating inputs, such as strings or images.

[Fuzzing](https://github.com/google/fuzzing) Refer this for more information.

These are all common fuzzing tools, but we will be discussing the CDF (crypto differential fuzzing) tool.

## CDF (crypto differential fuzzing)

CDF is a tool to automatically test the correctness and security of cryptographic software. CDF can detect implementation errors, compliance failures, side-channel leaks, and so on.

CDF implements a combination of unit tests with "differential fuzzing", an approach that compares the behavior of different implementations of the same primitives when fed edge cases and values maximizing the code coverage.

Unlike general-purpose fuzzers and testing software, CDF is:

* Smart: CDF knows what kind of algorithm it's testing and adapts to the tested functions.
* Fast: CDF tests only what needs to be tested and parallelizes its tests as much as possible.
* Polyvalent: CDF isn't specific to any language or API, but supports arbitrary executable programs or scripts.
* Portable: CDF will run on any Unix or Windows platform, since it is written in Go without any platform-specific dependencies.
* The purpose of CDF is to provide more efficient testing tool to developers and security researchers, being more effective than test vectors and cheaper than manual audit of formal verification.

[CDF](https://github.com/kudelskisecurity/cdf)Refer this for more information.

## INSTALLATION

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/b904c8ee-9a1b-4aed-b034-7172f36a3e32)

`git clone https://github.com/kudelskisecurity/cdf.git`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/93948bb5-3b0c-4030-8bb2-76f260c1c4ab)

### First build the cdf binary.

make

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/c6f3e138-bab8-4b89-bdfb-b6878af32e74)

` make examples-all`

will build all the examples.

while

`make examples-go`

will only build the Go examples.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/13256c96-a963-47f4-85c4-465f61c5366f)

`make test`

will run unit tests (of CDF).

you may want to view usage info by running

`cdf -h`

You may then try an example such as the rsaenc interface against the RSA OAEP Go and CryptoPP examples. Viewing CryptoPP as our reference, you can test the Go implementation by doing:


`cdf rsaenc /examples/oaep_rsa2048_go /examples/oaep_rsa2048_cryptopp`

This command will perform various tests specific to the rsaenc interface.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/5cf6c43f-e7c4-4a94-b3fb-a60396de9bb4)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/72d19193-05c0-49b5-ae64-4271e1c27751)

In this example, CDF should complain about the maximum public exponent size the Go implementation support: if we check its code we can see the public exponent is being stored as a normal integer, whereas in CryptoPP (and most other implementations), it is stored as a big integer. This is however by design and will likely not be changed.








