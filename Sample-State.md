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

  errors: {
    session: ["Incorrect username/password combination"]
  },

  session: { 
    currentUserId: 11,
    selectedChannelId: 2
  }
}
```