Run these queries in your SQL REPL.
```sql
drop table oc_bookmarks; drop table oc_bookmarks_tags; drop table oc_bookmarks_folders; drop table oc_bookmarks_folders_public; drop table oc_bookmarks_root_folders; drop table oc_bookmarks_shared_to_shares; drop table oc_bookmarks_shares; drop table oc_bookmarks_tree; drop table oc_bookmarks_shared_folders; delete from oc_migrations where app = 'bookmarks';
```