``` js
{
  entities: {
    pins: {
      1: {
        id: 1,
        board_id: 1,
        title: 'A cool picture'
        description: "this picture is sick",
        alt_text: '',
        image_url: "image.com",
        user_id: 1,
        comment_id: []
      },
      2: {
        id: 2,
        board_id: 2,
        title: 'My new painting'
        description: "I spent way too long on this portrait",
        alt_text: 'this painting is hot',
        image_url: "paintings.com",
        user_id: 3,
        comment_id: [1]
      },
      3: {
        id: 3,
        board_id: 3,
        title: 'Generic wallpaper',
        description: "This is a cool wallpaper",
        alt_text: 'wallpaper',
        image_url: "wallpaper.com",
        user_id: 2,
        comment_id: [1]
      },
    },
    users: {
      1: {
        id: 1,
        username: "The_photographer",
        pinsId: [1],
        boardsId: [3],
        followers: [2, 3],
        followings: [2],
        comment_id: [1]
      },
      2: {
        id: 2,
        username: "wallpaperbot",
        pinsId: [3],
        boardsId: [1],
        followers: [1, 3],
        followings: [1],
        comment_id: []
      },
      3: {
        id: 3,
        username: "acrylicgod",
        pinsId: [2],
        boardsId: [],
        followers: [],
        followings: [1, 2],
        comment_id: [1]
      }
    },
    boards: {
        1: {
           id: 1, 
           title: 2,
           user_id: 3,
           description: 'paintings',
           secret: false,
           pinsId: [2]
        },
        2: {
            id: 1, 
            title: 2,
            user_id: 3,
            description: 'cool photos',
            secret: false,
            pinsId: [1, 3]

         },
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
           following_id: 1
        },
        2: {
            id: 2,
            follower_id: 3,
            following_id: 1
        },
        3: {
            id: 3, 
            follower_id: 1,
            following_id: 2
         },
        4: {
            id: 4, 
            follower_id: 3,
            following_id: 2
         },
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