{
  entities: {
    boards: {
      1: {
        id: 1,
        author_id: 11,
        title: "Beautiful places in Asia"
        Description: "Some of the truly spectacular places in Asia"
        // author_id links this to user table
        
      },
      2: {
        id: 2,
        author_id: 11,
        title: "Breathtaking spots in Australia"
        Description: "Take a look at some of these places in Australia.""
      },
      3: {
        id: 3,
        author_id: 11,
        title: "Must visit places in Europe"
        Description: "These places are truly other-worldly"
      }
    },
    
    users: {
      11: {
        id: 11,
        username: "frodo",
        email: "frodobaggins@aol.com"
        image_url: "http://someurl"
        follower: ["sam gangee","the ring wraiths","Gollum"]
        followed: ["Gandalf's wise board","Reasons not to wear the ring"]
      }
      23: {
        id: 23,
        username: "bilbo",
        email: "bilbobaggins@aol.com",
        image_url: "http://someurl",
        follower: ["Frodo Baggins","Gollum"],
        followed: ["Gallidril's elvish secrets","Secrets of living forever without becoming a wraith"]
      },
      25: {
        id: 25,
        username: "gandalf",
        email: "gandalf@gmail.com",
        image_url: "http://someurl",
        follower: ["Frodo Baggins","Bilbo Baggins","Sam Gangee"],
        followed: ["How to defeat Sauron"]
      },
      57: {
        id: 57,
        username: "sarumanthewhite",
        email: "saruman@aol.com"
        image_url: "http://someurl"
        follower: ["Trolls"],
        followed: ["How to to steal the ring from Frodo"]
      }
    }

    pegs: {
      1: {
      id: 1,
      title: "How to steal the ring from Frodo"
      description: "Making evil plans to destroy Frodo, steal his ring and rule the world"
      author_id: 57
      }

      2: {
      id: 1,
      title: "Best places in middle earth"
      description: "Visiting middle earth and all the places there"
      author_id: 3
      }

      3: {
      id: 1,
      title: "Trip to crack of doom"
      description: "Travelling to crack of doom to destroy the ring."
      author_id: 5
      }
    }
    
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pegs: ["pegs title cannot be blank"],
    board: ["board title cannot be blank"]
  },
  session: { id: 57 }
}