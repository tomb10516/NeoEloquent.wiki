@Mulkave asked some really good questions about why we needed a new approach to soft deletes.  This is just one of the questions, but I'm using it as a starting point for documenting why this had to happen, and what I did about it.  The question was about the new Vinelab/NeoEloquent/Query/Builder::withSoftDeleted() method: "Is this different than withTrashed and trashed methods? http://laravel.com/docs/5.1/eloquent#querying-soft-deleted-models" (see https://github.com/tomb10516/NeoEloquent/commit/1abb46151142d63955f78c13ba55736092cdec09#commitcomment-14472106)

Yes, they do different things.

The original problem that this branch (https://github.com/tomb10516/NeoEloquent/tree/2.0.0-alpha-softdelete-fixes-PR) attempts to solve is that query clauses using the soft deleted "deleted_at" column did not work correctly with a number of NeoEloquent features, such as several kinds of relation operations. 

Some examples of what was wrong:
(note, for simplicity I will simply talk about there being a "deleted_at" column rather than say Model::getQualifiedDeletedAtColumn(), example code I give uses the models from https://github.com/tomb10516/NeoEloquent/blob/2.0.0-alpha-softdelete-fixes-PR/tests/functional/QueryingRelationsTest.php)

Some queries that had WITH clauses failed to pass a deleted_at column through the WITH section into the WHERE section. 

The following is supposed to return all posts that have at least one soft deletable comment:
```
        $posts = Post::has('commentDels')->get();
```
With the old soft delete support this generated the Cyper: 
MATCH (post:`Post`), (post)-[rel_comment_del_commentdel:COMMENT_DEL]->(commentdel:`CommentDel`) WITH post, count(commentdel) AS commentdel_count WHERE commentdel_count >= 1 and commentdel.deleted_at is null RETURN post

This contains an error: the WITH clauses do not pass the commentdel.deleted_at column, and the Cypher compiler gived an error when that column appears in a WHERE clause.

The root cause of the problem is that SQL has no WITH clauses, so Illuminate\Database\Eloquent\SoftDeletingScope checks the deleted_at column by simply adding a WHERE statement and does not need to consider whether the deleted_at column might have been filtered out by a WITH.  The Illuminate code for applying the soft deleting scope is:
```
   public function apply(Builder $builder, Model $model)
    {
        $builder->whereNull($model->getQualifiedDeletedAtColumn());
```

So this is problem 1: a simple whereNull() won't work for soft deletes, because at the time the soft delete scope is applied we do not yet know whether there will be a WITH statement in the query.

I solved this by overriding that SoftDeletingScope::apply method like so:
```
   public function apply(IlluminateBuilder $builder, IlluminateModel $model)
    {
        $builder->whereSoftDeleted('node', $builder->getQuery()->modelAsNode($model->getTable()), $model->getQualifiedDeletedAtColumn(), 'and', false);
```

the new whereSoftDeleted() method adds a special kind of WHERE clause to the parse tree that provide enough information to later stages of compilation that cause additional WITH clauses to be generated as needed for soft delete columns.  The Cypher output from the above example is now:

MATCH (post:`Post`), (post)-[rel_comment_del_commentdel:COMMENT_DEL]->(commentdel:`CommentDel`) WITH commentdel.deleted_at AS commentdel_deleted_at, post, count(commentdel) AS commentdel_count WHERE commentdel_count >= 1 and commentdel_deleted_at IS NULL  RETURN post

The other problem with the old soft delete system is that the SoftDeletingScope always creates the placeholder for the node from the node's label, and the rest of the compiler sometimes creates the placeholder named after a relation rather than the node.  Without going in to a lot of detail, if node A has a relation called bs() with node B the NeoEloquent compiler would sometimes output Cypher like

MATCH (a:`A`), (a)-[rel_to_b:A_HAS_A_B]->(bs:`B`) WHERE b.deleted_at IS NULL RETURN a

What makes this difficult is that the soft deleting scope is applied long before the NeoEloquent compiler decides to use "bs" as the placeholder for B rather than "b", so again we can't just use a whereNull("deleted_at"). (*see note at end about why we need to support placeholders named for relationships)

Again, without going in to a lot of detail, the WHERE clause new whereSoftDeleted() method generates stores information about whether the placeholder came from the node name, or a relationship name, and adjusts the placeholder name as needed later in compilation.

So now that we have exlained what the whereSoftDeleted() method does we can look at how it is different from withTrashed() and trashed() and similar methods:

SoftDeletes::trashed() - checks for presence of the "deleted_at" column in the model - performs no query

SoftDeletes::withTrashed() - creates a new query with the soft deleting scope removed, so no deleted_at column will appear in the query.  This works fine, because queries without soft deletes traits were working just fine, but withTrashed won't allow you to select based on whether something is soft deleted or not, it only allows you to ignore soft delete status.

SoftDeletes::onlyTrashed() - The old (Illuminate) version of this added a simple whereNotNull clause as a mirror image of the whereNull clause added by SoftDeletingScope::apply().  It caused errors under the same conditions.  The new version of onlyTrashed() actually calls whereSoftDeleted() internally.

* Note about why we need to support placeholders named after relations rather than only placeholders named after node labels:  I thought at first that the solution was to change NeoEloquent so that node placeholders were always named after the node label, like you get from the modelAsNode() method.  So I changed that, and spent an entire day in hell trying to make the mutation and eager loading systems work with that change.  The ability to use placeholders named after relations is built into these systems at a really low level.  A lot of the time the placeholder name is chosen by looking into the debug_backtrace and converting a function name into a placeholder.