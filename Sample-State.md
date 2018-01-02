NB: This file includes only what is strictly necessary for the 4 required MVP features

    {
      entities: {
        songs: {
          1: {
            id: 1,
            title: "Yellow Submarine",
            image: (...), //paperclip attachment
            audio: (...), //paperclip attachment
            userId: 11,
            commentIds: [45, 47, 48],
          },

          2: {
            id: 2,
            title: "Mindshift",
            image: (...), //paperclip attachment
            audio: (...), //paperclip attachment
            userId: 10,
            commentIds: [44, 46],
          },

          3: {
            id: 3,
            title: "Dear Prudence",
            image: (...), //paperclip attachment
            audio: (...), //paperclip attachment
            userId: 11,
            commentIds: [],
          },

        }

        comments: {
          44: {
            id: 44,
            body: "I love this song!",
            authorId: 12
          }
          45: {
            id: 45,
            body: "<3 the beatles!",
            authorId: 13
          }
          46: {
            id: 46,
            body: "woah...",
            authorId: 12
          }
          47: {
            id: 47,
            body: "This is my jam!!",
            authorId: 13
          }
          48: {
            id: 48,
            body: "but what even is a yellow submarine?",
            authorId: 13
          }
        },

        users: {
          10: {
            id: 10,
            username: "harry_potter",
            location: "London, UK",
            profileImage: "(...)", //paperclip attachment
            profileBanner: "(...)", //paperclip attachment (image)
            songIds: [2],
          },

          11: {
            id: 11,
            username: "hermione_granger",
            location: "London, UK",
            profileImage: "(...)", //paperclip attachment
            profileBanner: "(...)", //paperclip attachment
            songIds: [1, 3],
          },

          12: {
            id: 12,
            username: "ron_weasley",
            location: "London, UK",
            profileImage: "(...)", //paperclip attachment
            profileBanner: "(...)", //paperclip attachment
            songIds: [],
          },

          13: {
            id: 13,
            username: "dobby",
            location: "London, UK",
            profileImage: "(...)", //paperclip attachment
            profileBanner: "(...)", //paperclip attachment
            songIds: [],
          },
        }
      },

      ui: {
        songPlayer: {
          songId: 2,
          progress: 75, //percent out of 100
          playback: false,
          songQueue: [1, 3, 2,...] //list of song ids to be played in succession
        },
      },

      errors: {
        session: []
      },

      session: {
        currentUser: { id: 11, username: "hermione_granger" }
      }
    }
