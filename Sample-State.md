# Sample State
```js
{
  entities: {
    users: {
      2: {
        id: 2,
        email: 'apwb@dumbledore.com',
        displayName: 'Albus Dumbledore',
      },

      17: {
        id: 17,
        email: 'hpotter@hogwarts.com',
        displayName: 'Harry Potter',
      },

      20: {
        id: 20,
        email: 'hgranger@hogwarts.com',
        displayName: 'Hermione Granger',
      },

      22: {
        id: 22,
        email: 'rweasley@hogwarts.com',
        displayName: 'Ron Weasley',
      }
    },

    channels: {
      11: {
        id: 11,
        title: 'Golden Trio',
        private: true
      },

      33: {
        id: 33,
        title: 'Gryffindor Quidditch Team',
        private: true
      }
    },

    permissions: {
      11: {
        id: 11,
        userId: 3,
        channelId: 12
      },

      30: {
        id: 30,
        userId: 17,
        channelId: 11
      }
    },

    direct_messages: {
      56: {
        id: 56
      },

      94: {
        id: 94
      }
    },

    memberships: {
      30: {
        id: 30,
        userId: 55,
        directMessageId: 56
      },

      63: {
        id: 63,
        userId: 17,
        directMessageId: 98
      }
    },

    messages: {
      101: {
        id: 101,
        body: 'Practice @ 6am tmr',
        authorId: 35,
        chatId: 33
      },

      102: {
        id: 102,
        body: 'Seriously, that early?!',
        authorId: 17,
        chatId: 33
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    channelForm: ["Channel title cannot be blank"],
  },

  session: { currentUserId: 11 }
}
```