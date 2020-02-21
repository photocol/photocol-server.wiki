### Collection access
Collections may be set to either public or private. If it is set to public, all ACLs will be bypassed. If private, users may be added to the collection with one of the following access levels:

- Owner (edit access levels, edit and view images and image order)
- Edit access (edit and view images and image order)
- View access (view images)

### Image access
Anyone who has view access to a collection which contains an image can view the image. Only the owner of an image may add the image to a collection (that they have edit access to) or otherwise modify it, but any user who many view the image may duplicate the image and add it to any collection.

### Implementation
As described above, ACL is managed by collection, not by images (images can only be updated by their owners). Images to collections are implemented in a one-to-many structure, as well as users to collections. Images to their owners are implemented on a many-to-one structure.

See [DB Schemas][1] for more information on implementation.

### Standalone images
Note that images cannot be standalone -- they must exist within some collection.

[TODO: maybe create some private "default collection"?]
[TODO: can implement some sort of singleton collections (collections with only one image) can be used to share a single image at a time]

[1]: ./DB-schemas