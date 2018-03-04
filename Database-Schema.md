# Users
* t.string username
* t.string password_digest
* t.string session_token

# Tracks
* t.string title
* t.string artist
* t.string album
* t.integer user_id
* t.text lyrics

# Annotations
* t.text body
* t.integer start_index
* t.integer end_index
* t.integer track_id
* t.integer user_id

# Comments
* t.integer user_id
* t.integer track_id
* t.text body

# Upvotes
* t.integer value
* t.integer user_id
* t.integer comment_id
* t.integer annotation_id