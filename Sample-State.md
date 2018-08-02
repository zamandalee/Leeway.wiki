# Sample State
```js
{
  entities: {
    users: {
      2: {
        id: 2,
        email: 'apwb@dumbledore.com',
        display_name: 'Albus Dumbledore',
        img_url: 'https://pixabay.com/en/hogwarts-harry-potter-magic-school-3476786/'
      },

      17: {
        id: 17,
        email: 'hpotter@hogwarts.com',
        display_name: 'Harry Potter',
        img_url: 'https://pixabay.com/en/castle-sky-architecture-landscape-1176423/'
      },

      20: {
        id: 20,
        email: 'hgranger@hogwarts.com',
        display_name: 'Hermione Granger',
        img_url: 'https://pixabay.com/en/handwriting-s%C3%BCtterlin-vintage-1362879/'
      },

      22: {
        id: 22,
        email: 'rweasley@hogwarts.com',
        display_name: 'Ron Weasley',
        img_url: 'https://pixabay.com/en/harry-potter-gryffindor-2240526/'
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
        user_id: 3,
        channel_id: 12
      },

      30: {
        id: 30,
        user_id: 17,
        channel_id: 11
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
        user_id: 55,
        direct_message_id: 56
      },

      63: {
        id: 63,
        user_id: 17,
        direct_message_id: 98
      }
    },

    messages: {
      101: {
        id: 101,
        body: 'Practice @ 6am tmr',
        user_id: 35,
        chat_id: 33
      },

      102: {
        id: 102,
        body: 'Seriously, that early?!',
        user_id: 17,
        chat_id: 33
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