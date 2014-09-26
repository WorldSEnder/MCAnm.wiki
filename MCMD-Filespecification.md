## The MCMD File format

.mcmd is a binary file-type that holds the visual data of a model. It also offers a way to identify the author uniquely.

Without further-a-do here is the current file specification:

### &#60;File>

fieldtype | fieldlength | description
----------|-------------|-------------
unsigned long | 8 bytes | magic number, must be 0x4d484643204d444cL
unsigned long | 8 bytes | UUIDmost, uniquely identifies a model
unsigned long | 8 bytes | UUIDleast, different versions of the same model should have the same UUID
&#60;String> | ? bytes | Artist's name
unsigned int | 4 bytes | (**v**) file version
&#60;FileV&#8203;**v**> | ? bytes | Differs for different file versions

Currently the following File versions are currently in effect: Version 1

### &#60;FileV1>

fieldtype | fieldlength | description
----------|-------------|-------------
unsigned byte | 1 byte | (**n**) number of parts
unsigned byte | 1 byte | (**m**) number of bones
&#60;ModelPart>[&#8203;**n**] | ? bytes | array of model parts, tightly packed
&#60;ModelBone>[&#8203;**m**] | ? bytes | array of bones, tightly packed
unsigned byte[&#8203;**m**] | **m** bytes | bone's parents as indices in the above list, 0xFF means no parent<br> must result in a tree-ish structure

<&#60; placeholder for more file versions>

### &#60;ModelPart>