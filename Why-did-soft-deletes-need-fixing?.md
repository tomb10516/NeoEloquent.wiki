@Mulkave asked some really good questions about why we needed a new approach to soft deletes.  This is just one of the questions, but I'm using it as a starting point for documenting why this had to happen, and what I did about it.  The question was about the new Vinelab/NeoEloquent/Query/Builder::withSoftDeleted() method: "Is this different than withTrashed and trashed methods? http://laravel.com/docs/5.1/eloquent#querying-soft-deleted-models" (see https://github.com/tomb10516/NeoEloquent/commit/1abb46151142d63955f78c13ba55736092cdec09#commitcomment-14472106)

Yes, they do different things.  The original problem that this branch attempts to solve is that query clauses using the soft deleted "deleted_at" column did not work correctly with a number of NeoEloquent features, such as several kinds of relation operations. 

Some examples of what was wrong:
(note, for simplicity I will simply talk about there being a "deleted_at" column rather than say Model::getQualifiedDeletedAtColumn(), example code I give uses the models from https://github.com/tomb10516/NeoEloquent/blob/2.0.0-alpha-softdelete-fixes-PR/tests/functional/QueryingRelationsTest.php)

Some queries that had WITH clauses failed to pass a deleted_at column through the WITH section into the WHERE section. 

The following is supposed to return all posts that have at least one soft deletable comment:
```
        $posts = Post::has('commentDels')->get();
```
With the old soft delete support this generated the Cyper:
```
MATCH (post:`Post`), (post)-[rel_comment_del_commentdel:COMMENT_DEL]->(commentdel:`CommentDel`) WITH post, count(commentdel) AS commentdel_count WHERE commentdel_count >= 1 and commentdel.deleted_at is null RETURN post
```

 The other being that the SoftDeletingScope always creates the placeholder for the node from the nodes label, and the rest of the compiler sometimes creates the placeholder named after a relation rather than the node.

the withTrashed() and trashed() methods that are part of the SoftDeletes trait do:

SoftDeletes::trashed() - checks for presence of the "deleted_at" column in the model - performs no query, so not part of this problem
SoftDeletes::withTrashed() - creates a new query with the soft deleting scope removed, so no deleted_at column will appear in the query.  This works fine, but won't allow you to select only soft deleted nodes, which WhereSoftDeleted can if $not = true.
SoftDeletes::onlyTrashed() - 


This method (which will be renamed with lower case initial letter) creates the where clause,

Thanks for reminding me!