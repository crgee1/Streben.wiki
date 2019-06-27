```
user_id references users
chirp_id references chirps
index on [:chirp_id, :user_id], unique: true