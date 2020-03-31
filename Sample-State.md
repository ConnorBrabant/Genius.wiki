```{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "January 28",
        artist_id: 1,
        album_id: 1,
        song_annotations: [2, 4, 7],
        song_comments: [1, 2, 3],
      },
      2: {
        id: 2,
        title: "Blinding Lights",
        artist_id: 8,
        album_id: 2,
        song_annotations: [11, 12, 19],
        song_comments: [4, 6, 8]
      },
      3: {
        id: 3,    
        title: "100 Grandkids",
        artist_id: 4,
        album_id: 3,
        song_annotations: [6, 8, 9],
        song_comments: [10,11]
      }
    },
    artists: {
      1: {
        id: 1,
        name: "J Cole",
      },
      2: {
        id: 2,
        username: "The Weeknd",
      },
      3: {
        id: 3,
        name: "Mac Miller",
      }
albums
    users: {
      1: {
        id: 1,
        username: "bbantx11",
        authoredAnnotationIds: [1,2,3,4,5],
        likedCommentIds: [4,7],
      },
      2: {
        id: 2,
        username: "superGenius",
        authoredAnnotationIds: [6,7],
        likedCommentIds: [9,10],
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    annotations: ["Annotations cannot be blank"],
comments: ["Comments cannot be blank"]

  },
  session: { currentUserId: 1 }
}```