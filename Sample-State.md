``` js
{
  entities: {
    pins: {
      1: {
        id: 1,
        board_id: 1,
        title: 'A cool picture',
        description: "I think this picture is sick",
        alt_text: '',
        image_url: "image.com",
        user_id: 1,
      },
      2: {
        id: 2,
        board_id: 2,
        title: 'My new painting',
        description: "I spent way too long on this portrait",
        alt_text: 'My new painting',
        image_url: "paintings.com",
        user_id: 3,
      },
      3: {
        id: 3,
        board_id: 3,
        title: 'Generic wallpaper',
        description: "This is a cool wallpaper",
        alt_text: 'wallpaper',
        image_url: "wallpaper.com",
        user_id: 2,
      },
    },
    users: {
      1: {
        id: 1,
        username: "The_photographer"
      },
      2: {
        id: 2,
        username: "wallpaperbot"
      },
      3: {
        id: 3,
        username: "acrylicgod"
      }
    },
    boards: {
        1: {
           id: 1, 
           title: 2,
           user_id: 1,
           description: ,
           secret: false
        }
    },
    comments: {
        1: {
           id: 1, 
           body: 'this painting sucks',
           author_id: 1,
           pin_id: 2,
           secret: false
        }
    },
    follows: {
        1: {
           id: 1, 
           follower_id: 2,
           following_id: 1,
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Title cannot be blank"],
    boardForm: ["Title cannot be blank"],
    commentForm: ["Body cannot be blank"]
  },
  session: { currentUserId: 2 }
}
```