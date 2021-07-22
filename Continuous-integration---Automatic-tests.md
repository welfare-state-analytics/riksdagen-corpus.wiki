The corpus has some continuous integration and automatic testing associated with it. This consists of several tests, plus a mechanism that keeps track of manual / automatic curations.

# Manual / automatic curations

Each paragraph has its hash associated with its ```n``` attribute. The ```n``` attribute is used since it can be used to store numeric values about the element, and has no special meaning in the Parla-Clarin schema. However, if the , the ```n``` attribute is populated with "manual" instead of the hash.

The test that flags changes that break this policy is still a work in progress.