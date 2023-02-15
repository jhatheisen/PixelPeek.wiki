```
{
    session: {
      user: {
         id: 1,
         name: 'Demo'
      }
    },
    photos: {
        allPhotos: {
            1: {
                id: 1,
                title: "Capital Records",
                description: "cool sky scraper in california",
                city: "Los Angeles",
                state: "California",
                country: "USA",
                img_url: "superawesomeurlhere.com",
                user_id: 1,
                createdAt: "2023-02-13 09:50:21.708791"
            }
        },
        singlePhoto: {
            id: 1,
            title: "Capital Records",
            description: "cool sky scraper in california",
            city: "Los Angeles",
            state: "California",
            country: "USA",
            img_url: "superawesomeurlhere.com",
            user_id: 1,
            user: {
                id: 1,
                username:"Skyscrapers"
            },
            createdAt: "2023-02-13 09:50:21.708791"
            comments: {
                1:{
                    id: 1,
                    comment: "what a cool skyscraper",
                    createdAt: "2023-02-13 09:50:21.708791"
                }
            },
            albums: {
                1:{
                    id: 1,
                    album_name:"Skyscrapers",
                },
                2:{
                    id: 2,
                    album_name:"Cyberpunk",
                }
            },
            tags: {
                1:{
                    id: 1,
                    tag_name:"Night",
                },
                2:{
                    id: 2,
                    tag_name:"Tall",
                }
            }
        },
    }
    albums: {
        singleAlbum: {
            1: {
                id: 1,
                album_name: "Cool Skyscapers",
                photos: 
                {
                    1: {
                        id: 1,
                        title: "Capital Records",
                        description: "cool sky scraper in california",
                        city: "Los Angeles",
                        state: "California",
                        country: "USA",
                        img_url: "superawesomeurlhere.com",
                        user_id: 1,
                        createdAt: "2023-02-13 09:50:21.708791"
                    },
                    2: {
                        id: 2,
                        title: "Fancy Hotel",
                        description: "cool hotel skyscraper in San Francisco",
                        city: "San Francisco",
                        state: "California",
                        country: "USA",
                        img_url: "superawesomeurlhere.com",
                        user_id: 2,
                        createdAt: "2023-02-13 09:50:21.708791"
                    },            
                }
            }    
        },
        albums: {
            1: {
                id: 1,
                album_name: "Cool Skyscapers",
            },
            2: {
                id: 2,
                album_name: "Great Skyscapers",
            },
        }
    }
 }
```