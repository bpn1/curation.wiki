API supports Version and Subject right now

# Pagination

Works with token based pagination.

To paginate add `next` as GET param. The `next` param should come from the client and should be the last fetched element. Together with `count`, this returns the next `count` entries after `next`.

For more information look at the [express-cassandra doc](http://express-cassandra.readthedocs.io/en/latest/find/#find-token-based-pagination).

# Subject
* **URL**: /api/subjects

  * **METHOD**: GET

      Returns "all" subjects.

    * *Params*
      * **count**: the number of subjects returned. Default: 20
      * **name**: Exact name of the entities
      * **aliases**: **Does not work** probably some restriction in Cassandra
      * **category**: Exact category
      * **properties**: One exact value of a property
      * **relations**: **Does not work** probably some restriction in Cassandra
    

  * **METHOD**: POST

      Create subject by supplying a body with needed fields.
      UUID is generated automatically.
      All not specified fields are null by default.

* **URL**: /api/subjects/:id

  `id=[string representing a uuid]`

  * **METHOD**: GET

    Returns subject specified by id.

  * **METHOD**: PUT

      Updates subject in database.
      Body should contain fields and values to update.
      eg: `{field1: updatedvalue}`

  * **METHOD**: DELETE

    Deletes the subject with given id.

# Version
* **URL**: /api/versions

  * **METHOD**: GET

      Returns "all" versions.
    * *Params*
      * **count**: the number of versions returned. Default: 20
      * **program**: Exact name of the program
      * **datasources**: One exact item inside the datasources list
 
  * **METHOD**: POST

      Create version by supplying a body with needed fields.
      UUID is generated automatically.
      All not specified fields are null by default.

* **URL**: /api/versions/:version

  `id=[string representing a timeuuid]`

  * **METHOD**: GET

    Returns versions specified by version.

  * **METHOD**: PUT

      Updates version in database.
      Body should contain fields and values to update.
      eg: `{field1: updatedvalue}`

  * **METHOD**: DELETE

    Deletes the version with given version.