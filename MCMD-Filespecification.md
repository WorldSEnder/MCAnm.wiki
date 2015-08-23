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

<placeholder for more file versions>

### &#60;ModelPart>

fieldtype | fieldlength | description
----------|-------------|-------------
unsigned short | 2 bytes | (**p**) number of points in this part
unsigned short | 2 bytes | (**f**) number of faces (must be triangles) of this part
&#60;String> | ? btyes | name of this part
&#60;Material> | ? bytes | material on this part
&#60;Point>[&#8203;**p**] | ? btyes | array of points, tightly packed
unsigned short[3*&#8203;**f**]  | ? bytes | render order of the points as indices. Each tripple makes up one face.

### &#60;ModelBone>

fieldtype | fieldlength | description
----------|-------------|-------------
&#60;String> | ? bytes | name of the bone
&#60;Quaternion> | 16 bytes | rotation of this bone (in its parent's local matrix)
&#60;Vector3> | 12 bytes | offset of this bone (in its parent's local matrix)


### &#60;Material>

### &#60;Point>

fieldtype | fieldlength | description
----------|-------------|-------------
&#60;Vector3> | 12 bytes | coordinates of the point in model space
&#60;Vector3> | 12 bytes | normal vector of this point
&#60;Vector2> | 8 bytes | texture coordinates of this point
&#60;Bindings> | ? btyes | bone/transform bindings of this point


### &#60;Quaternion>

fieldtype | fieldlength | description
----------|-------------|-------------
float | 4 bytes | x-value of the quaternion
float | 4 bytes | y-value of the quaternion
float | 4 bytes | z-value of the quaternion
float | 4 bytes | w-value of the quaternion

### &#60;Vector3>

fieldtype | fieldlength | description
----------|-------------|-------------
float | 4 bytes | x-value of the vector
float | 4 bytes | y-value of the vector
float | 4 bytes | z-value of the vector

### &#60;Vector2>

fieldtype | fieldlength | description
----------|-------------|-------------
float | 4 bytes | x-value of the vector
float | 4 bytes | y-value of the vector

### &#60;Bindings>

&#60;Bindings> = &#60;Binding> &#60;Binding> &#60;Binding> &#60;Binding> |
&#60;Binding> &#60;Binding> &#60;Binding> "0xFF" |
&#60;Binding> &#60;Binding> "0xFF" |
&#60;Binding> "0xFF" |
"0xFF"

### &#60;String>

&#60;String> = &#60;char> &#60;String> | "0x00"

&#60;char> is any valid unicode UTF-8 byte sequence except 0x00.