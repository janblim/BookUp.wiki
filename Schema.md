
![Screenshot 2024-10-04 at 4 48 15 PM](https://github.com/user-attachments/assets/3a136b41-84f4-4b50-9ea8-32e39fb19ad3)


```

Table users {
  id integer pk unique
  first_name string
  last_name string
  user_name string
  address string
  email email
  ups integer
  downs integer
  picture string
  hashed_password password
  createdAt datetime
  updatedAt datetime
}

Table books {
  id integer pk unique
  user_id integer
  title string
  author string
  amazon string
  ups integer
  downs integer
  description string
  genre string
  createdAt datetime
  updatedAt datetime
}

Table posts {
  id integer pk unique
  book_id integer
  op_id integer
  ups integer
  downs integer
  text string
  createdAt datetime
  updatedAt datetime
}

Table comments {
  id integer pk unique
  user_id integer
  post_id integer
  text string
  ups integer
  downs integer
  createdAt datetime
  updatedAt datetime
}

Table fav_books {
  id integer pk unique
  user_id integer
  book_id integer
  createdAt datetime
  updatedAt datetime
}

Table friends {
  id integer pk unique
  user_id integer
  friend_id integer
}

Table book_ups {
  id integer pk unique
  user_id integer
  book_id integer
  up boolean
}

Table post_ups {
  id integer pk unique
  user_id integer
  post_id integer
  up boolean
}

Table comment_ups {
  id integer pk unique
  user_id integer
  comment_id integer
  up boolean
}

Ref: books.user_id > users.id
Ref: fav_books.user_id > users.id
Ref: fav_books.book_id > books.id
Ref: posts.op_id > users.id
Ref: friends.user_id > users.id
Ref: friends.friend_id > users.id
Ref: comments.user_id > users.id
Ref: comments.post_id > posts.id
Ref: posts.book_id > books.id
Ref: book_ups.user_id > users.id
Ref: post_ups.user_id > users.id
Ref: comment_ups.user_id > users.id
Ref: book_ups.book_id > books.id
Ref: post_ups.post_id > posts.id
Ref: comment_ups.comment_id > comments.id

```