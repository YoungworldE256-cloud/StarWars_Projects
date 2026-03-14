# Task 1: List ALl Films
# Request 

{
    allFilms {
        films {
            title
        }
    }
}

# Response 

{
  "data": {
    "allFilms": {
      "films": [
        {
          "title": "A New Hope"
        },
        {
          "title": "The Empire Strikes Back"
        },
        {
          "title": "Return of the Jedi"
        },
        {
          "title": "The Phantom Menace"
        },
        {
          "title": "Attack of the Clones"
        },
        {
          "title": "Revenge of the Sith"
        },
        {
          "title": "The Force Awakens"
        }
      ]
    }
  }
}


# Task 2: Fetch a Specific Character
# Request 

{
  person(id: "cGVvcGxlOjE=") {
    name
  }
}

# Response 

{
  "data": {
    "person": {
      "name": "Luke Skywalker"
    }
  }
}


# Task 3: Explore Planets

# Request 

{
  allPlanets (first: 5) {
    planets {
      name
    }
  }
}

# Response 

{
  "data": {
    "allPlanets": {
      "planets": [
        {
          "name": "Tatooine"
        },
        {
          "name": "Alderaan"
        },
        {
          "name": "Yavin IV"
        },
        {
          "name": "Hoth"
        },
        {
          "name": "Dagobah"
        }
      ]
    }
  }
}

# Task 4 : Starships Information
# Request

{
  allStarships (first: 3) {
    starships {
      name
      model
    }
  }
}

# Reponse 

{
  "data": {
    "allStarships": {
      "starships": [
        {
          "name": "CR90 corvette",
          "model": "CR90 corvette"
        },
        {
          "name": "Star Destroyer",
          "model": "Imperial I-class Star Destroyer"
        },
        {
          "name": "Sentinel-class landing craft",
          "model": "Sentinel-class landing craft"
        }
      ]
    }
  }
}

# Intermediate Tasks
# Task 5: Character and Their Starships:
# Request 

{
  allPeople (first: 5) {
    people {
      name 
      starshipConnection {
        starships {
          name
        }
      }
    }
  }
}

# Response 

{
  "data": {
    "allPeople": {
      "people": [
        {
          "name": "Luke Skywalker",
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              },
              {
                "name": "Imperial shuttle"
              }
            ]
          }
        },
        {
          "name": "C-3PO",
          "starshipConnection": {
            "starships": []
          }
        },
        {
          "name": "R2-D2",
          "starshipConnection": {
            "starships": []
          }
        },
        {
          "name": "Darth Vader",
          "starshipConnection": {
            "starships": [
              {
                "name": "TIE Advanced x1"
              }
            ]
          }
        },
        {
          "name": "Leia Organa",
          "starshipConnection": {
            "starships": []
          }
        }
      ]
    }
  }
}

# Task 6: Species and Their Languages
# Request: 

{
  allSpecies (first: 5) {
    species {
      name
      language
    }
  }
}

# Request:

{
  "data": {
    "allSpecies": {
      "species": [
        {
          "name": "Human",
          "language": "Galactic Basic"
        },
        {
          "name": "Droid",
          "language": "n/a"
        },
        {
          "name": "Wookiee",
          "language": "Shyriiwook"
        },
        {
          "name": "Rodian",
          "language": "Galatic Basic"
        },
        {
          "name": "Hutt",
          "language": "Huttese"
        }
      ]
    }
  }
}

# Task 7: lanets and Their Climates
# Request 

{
  allPlanets (first: 5) {
    planets {
      name
      climates
    }
  }
}

# Response 

{
  "data": {
    "allPlanets": {
      "planets": [
        {
          "name": "Tatooine",
          "climates": [
            "arid"
          ]
        },
        {
          "name": "Alderaan",
          "climates": [
            "temperate"
          ]
        },
        {
          "name": "Yavin IV",
          "climates": [
            "temperate",
            "tropical"
          ]
        },
        {
          "name": "Hoth",
          "climates": [
            "frozen"
          ]
        },
        {
          "name": "Dagobah",
          "climates": [
            "murky"
          ]
        }
      ]
    }
  }
}

# Task 8: Vehicles and Their Costs
# Request 

{
  allVehicles (first: 3) {
    vehicles {
      name
      costInCredits
    }
  }
}

# Response 

{
  "data": {
    "allVehicles": {
      "vehicles": [
        {
          "name": "Sand Crawler",
          "costInCredits": 150000
        },
        {
          "name": "T-16 skyhopper",
          "costInCredits": 14500
        },
        {
          "name": "X-34 landspeeder",
          "costInCredits": 10550
        }
      ]
    }
  }
}

# Advanced Task
# Task 9: Characters in a Specific Film
# Request 

{
  allFilms {
    films {
      id 
      characterConnection {
        characters {
          name
        }
      }
    }
  }
}

# Response 

{
  "data": {
    "allFilms": {
      "films": [
        {
          "id": "ZmlsbXM6MQ==",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "R5-D4"
              },
              {
                "name": "Biggs Darklighter"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Greedo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Jek Tono Porkins"
              },
              {
                "name": "Raymus Antilles"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6Mg==",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "IG-88"
              },
              {
                "name": "Bossk"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Lobot"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6Mw==",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Mon Mothma"
              },
              {
                "name": "Arvel Crynyd"
              },
              {
                "name": "Wicket Systri Warrick"
              },
              {
                "name": "Nien Nunb"
              },
              {
                "name": "Bib Fortuna"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6NA==",
          "characterConnection": {
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Qui-Gon Jinn"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Finis Valorum"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Roos Tarpals"
              },
              {
                "name": "Rugor Nass"
              },
              {
                "name": "Ric Olié"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Sebulba"
              },
              {
                "name": "Quarsh Panaka"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Darth Maul"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Ratts Tyerel"
              },
              {
                "name": "Dud Bolt"
              },
              {
                "name": "Gasgano"
              },
              {
                "name": "Ben Quadinaros"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Yarael Poof"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6NQ==",
          "characterConnection": {
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              },
              {
                "name": "Gregar Typho"
              },
              {
                "name": "Cordé"
              },
              {
                "name": "Cliegg Lars"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Barriss Offee"
              },
              {
                "name": "Dormé"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "Jango Fett"
              },
              {
                "name": "Zam Wesell"
              },
              {
                "name": "Dexter Jettster"
              },
              {
                "name": "Lama Su"
              },
              {
                "name": "Taun We"
              },
              {
                "name": "Jocasta Nu"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Wat Tambor"
              },
              {
                "name": "San Hill"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Sly Moore"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6Ng==",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Grievous"
              },
              {
                "name": "Tarfful"
              },
              {
                "name": "Raymus Antilles"
              },
              {
                "name": "Sly Moore"
              },
              {
                "name": "Tion Medon"
              }
            ]
          }
        },
        {
          "id": "ZmlsbXM6Nw==",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Finn"
              },
              {
                "name": "Rey"
              },
              {
                "name": "Poe Dameron"
              },
              {
                "name": "BB8"
              },
              {
                "name": "Captain Phasma"
              }
            ]
          }
        }
      ]
    }
  }
}

# Task 10:Multi-Film Characters 
# Request 

{
  allPeople (first: 15) {
    people {
      name 
      filmConnection {
        totalCount 
        
      }
    }
  }
}

# Response 

{{
  "data": {
    "allPeople": {
      "people": [
        {
          "name": "Luke Skywalker",
          "filmConnection": {
            "totalCount": 5
          }
        },
        {
          "name": "C-3PO",
          "filmConnection": {
            "totalCount": 6
          }
        },
        {
          "name": "R2-D2",
          "filmConnection": {
            "totalCount": 7
          }
        },
        {
          "name": "Darth Vader",
          "filmConnection": {
            "totalCount": 4
          }
        },
        {
          "name": "Leia Organa",
          "filmConnection": {
            "totalCount": 5
          }
        },
        {
          "name": "Owen Lars",
          "filmConnection": {
            "totalCount": 3
          }
        },
        {
          "name": "Beru Whitesun lars",
          "filmConnection": {
            "totalCount": 3
          }
        },
        {
          "name": "Obi-Wan Kenobi",
          "filmConnection": {
            "totalCount": 6
          }
        },
        {
          "name": "Anakin Skywalker",
          "filmConnection": {
            "totalCount": 3
          }
        },
        {
          "name": "Wilhuff Tarkin",
          "filmConnection": {
            "totalCount": 2
          }
        },
        {
          "name": "Chewbacca",
          "filmConnection": {
            "totalCount": 5
          }
        },
        {
          "name": "Han Solo",
          "filmConnection": {
            "totalCount": 4
          }
        },
        {
        }
      ]
    }
  }
}

# Task 11: Aggregate Film Statistics
# Request

{
  allFilms {
    films {
      title 
      characterConnection {
        totalCount
        characters {
          name
        }
      }
    }
  }
}


# Response 

{
  "data": {
    "allFilms": {
      "films": [
        {
          "title": "A New Hope",
          "characterConnection": {
            "totalCount": 18,
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "R5-D4"
              },
              {
                "name": "Biggs Darklighter"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Greedo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Jek Tono Porkins"
              },
              {
                "name": "Raymus Antilles"
              }
            ]
          }
        },
        {
          "title": "The Empire Strikes Back",
          "characterConnection": {
            "totalCount": 16,
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "IG-88"
              },
              {
                "name": "Bossk"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Lobot"
              }
            ]
          }
        },
        {
          "title": "Return of the Jedi",
          "characterConnection": {
            "totalCount": 20,
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Mon Mothma"
              },
              {
                "name": "Arvel Crynyd"
              },
              {
                "name": "Wicket Systri Warrick"
              },
              {
                "name": "Nien Nunb"
              },
              {
                "name": "Bib Fortuna"
              }
            ]
          }
        },
        {
          "title": "The Phantom Menace",
          "characterConnection": {
            "totalCount": 34,
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Qui-Gon Jinn"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Finis Valorum"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Roos Tarpals"
              },
              {
                "name": "Rugor Nass"
              },
              {
                "name": "Ric Olié"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Sebulba"
              },
              {
                "name": "Quarsh Panaka"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Darth Maul"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Ratts Tyerel"
              },
              {
                "name": "Dud Bolt"
              },
              {
                "name": "Gasgano"
              },
              {
                "name": "Ben Quadinaros"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Yarael Poof"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              }
            ]
          }
        },
        {
          "title": "Attack of the Clones",
          "characterConnection": {
            "totalCount": 40,
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              },
              {
                "name": "Gregar Typho"
              },
              {
                "name": "Cordé"
              },
              {
                "name": "Cliegg Lars"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Barriss Offee"
              },
              {
                "name": "Dormé"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "Jango Fett"
              },
              {
                "name": "Zam Wesell"
              },
              {
                "name": "Dexter Jettster"
              },
              {
                "name": "Lama Su"
              },
              {
                "name": "Taun We"
              },
              {
                "name": "Jocasta Nu"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Wat Tambor"
              },
              {
                "name": "San Hill"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Sly Moore"
              }
            ]
          }
        },
        {
          "title": "Revenge of the Sith",
          "characterConnection": {
            "totalCount": 34,
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Grievous"
              },
              {
                "name": "Tarfful"
              },
              {
                "name": "Raymus Antilles"
              },
              {
                "name": "Sly Moore"
              },
              {
                "name": "Tion Medon"
              }
            ]
          }
        },
        {
          "title": "The Force Awakens",
          "characterConnection": {
            "totalCount": 11,
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Finn"
              },
              {
                "name": "Rey"
              },
              {
                "name": "Poe Dameron"
              },
              {
                "name": "BB8"
              },
              {
                "name": "Captain Phasma"
              }
            ]
          }
        }
      ]
    }
  }
}

# Complex Task 
# Task 12:Full Character Profiles 
# Request 

{
  allPeople {
    people {
      name
      gender
      birthYear
      filmConnection {
        films {
          title
        }
      }
      starshipConnection {
        starships {
          name
        }
      }
      homeworld {
        name
      }
    }
  }
}

# Response 


{
  "data": {
    "allPeople": {
      "people": [
        {
          "name": "Luke Skywalker",
          "gender": "male",
          "birthYear": "19BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "Revenge of the Sith"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              },
              {
                "name": "Imperial shuttle"
              }
            ]
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "C-3PO",
          "gender": "n/a",
          "birthYear": "112BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "R2-D2",
          "gender": "n/a",
          "birthYear": "33BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Darth Vader",
          "gender": "male",
          "birthYear": "41.9BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "TIE Advanced x1"
              }
            ]
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Leia Organa",
          "gender": "female",
          "birthYear": "19BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "Revenge of the Sith"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Alderaan"
          }
        },
        {
          "name": "Owen Lars",
          "gender": "male",
          "birthYear": "52BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Beru Whitesun lars",
          "gender": "female",
          "birthYear": "47BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "R5-D4",
          "gender": "n/a",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Biggs Darklighter",
          "gender": "male",
          "birthYear": "24BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              }
            ]
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Obi-Wan Kenobi",
          "gender": "male",
          "birthYear": "57BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Jedi starfighter"
              },
              {
                "name": "Trade Federation cruiser"
              },
              {
                "name": "Naboo star skiff"
              },
              {
                "name": "Jedi Interceptor"
              },
              {
                "name": "Belbullab-22 starfighter"
              }
            ]
          },
          "homeworld": {
            "name": "Stewjon"
          }
        },
        {
          "name": "Anakin Skywalker",
          "gender": "male",
          "birthYear": "41.9BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Naboo fighter"
              },
              {
                "name": "Trade Federation cruiser"
              },
              {
                "name": "Jedi Interceptor"
              }
            ]
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Wilhuff Tarkin",
          "gender": "male",
          "birthYear": "64BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Eriadu"
          }
        },
        {
          "name": "Chewbacca",
          "gender": "male",
          "birthYear": "200BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "Revenge of the Sith"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "Imperial shuttle"
              }
            ]
          },
          "homeworld": {
            "name": "Kashyyyk"
          }
        },
        {
          "name": "Han Solo",
          "gender": "male",
          "birthYear": "29BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "Imperial shuttle"
              }
            ]
          },
          "homeworld": {
            "name": "Corellia"
          }
        },
        {
          "name": "Greedo",
          "gender": "male",
          "birthYear": "44BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Rodia"
          }
        },
        {
          "name": "Jabba Desilijic Tiure",
          "gender": "hermaphrodite",
          "birthYear": "600BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Nal Hutta"
          }
        },
        {
          "name": "Wedge Antilles",
          "gender": "male",
          "birthYear": "21BBY",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              }
            ]
          },
          "homeworld": {
            "name": "Corellia"
          }
        },
        {
          "name": "Jek Tono Porkins",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              }
            ]
          },
          "homeworld": {
            "name": "Bestine IV"
          }
        },
        {
          "name": "Yoda",
          "gender": "male",
          "birthYear": "896BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Palpatine",
          "gender": "male",
          "birthYear": "82BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Boba Fett",
          "gender": "male",
          "birthYear": "31.5BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Slave 1"
              }
            ]
          },
          "homeworld": {
            "name": "Kamino"
          }
        },
        {
          "name": "IG-88",
          "gender": "none",
          "birthYear": "15BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Bossk",
          "gender": "male",
          "birthYear": "53BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Trandosha"
          }
        },
        {
          "name": "Lando Calrissian",
          "gender": "male",
          "birthYear": "31BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              },
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Millennium Falcon"
              }
            ]
          },
          "homeworld": {
            "name": "Socorro"
          }
        },
        {
          "name": "Lobot",
          "gender": "male",
          "birthYear": "37BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Empire Strikes Back"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Bespin"
          }
        },
        {
          "name": "Ackbar",
          "gender": "male",
          "birthYear": "41BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              },
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Mon Cala"
          }
        },
        {
          "name": "Mon Mothma",
          "gender": "female",
          "birthYear": "48BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Chandrila"
          }
        },
        {
          "name": "Arvel Crynyd",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "A-wing"
              }
            ]
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Wicket Systri Warrick",
          "gender": "male",
          "birthYear": "8BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Endor"
          }
        },
        {
          "name": "Nien Nunb",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Millennium Falcon"
              }
            ]
          },
          "homeworld": {
            "name": "Sullust"
          }
        },
        {
          "name": "Qui-Gon Jinn",
          "gender": "male",
          "birthYear": "92BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Nute Gunray",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Cato Neimoidia"
          }
        },
        {
          "name": "Finis Valorum",
          "gender": "male",
          "birthYear": "91BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Coruscant"
          }
        },
        {
          "name": "Padmé Amidala",
          "gender": "female",
          "birthYear": "46BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Naboo fighter"
              },
              {
                "name": "H-type Nubian yacht"
              },
              {
                "name": "Naboo star skiff"
              }
            ]
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Jar Jar Binks",
          "gender": "male",
          "birthYear": "52BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Roos Tarpals",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Rugor Nass",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Ric Olié",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Naboo Royal Starship"
              }
            ]
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Watto",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Toydaria"
          }
        },
        {
          "name": "Sebulba",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Malastare"
          }
        },
        {
          "name": "Quarsh Panaka",
          "gender": "male",
          "birthYear": "62BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Shmi Skywalker",
          "gender": "female",
          "birthYear": "72BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Darth Maul",
          "gender": "male",
          "birthYear": "54BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Scimitar"
              }
            ]
          },
          "homeworld": {
            "name": "Dathomir"
          }
        },
        {
          "name": "Bib Fortuna",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Return of the Jedi"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Ryloth"
          }
        },
        {
          "name": "Ayla Secura",
          "gender": "female",
          "birthYear": "48BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Ryloth"
          }
        },
        {
          "name": "Ratts Tyerel",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Aleen Minor"
          }
        },
        {
          "name": "Dud Bolt",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Vulpter"
          }
        },
        {
          "name": "Gasgano",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Troiken"
          }
        },
        {
          "name": "Ben Quadinaros",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tund"
          }
        },
        {
          "name": "Mace Windu",
          "gender": "male",
          "birthYear": "72BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Haruun Kal"
          }
        },
        {
          "name": "Ki-Adi-Mundi",
          "gender": "male",
          "birthYear": "92BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Cerea"
          }
        },
        {
          "name": "Kit Fisto",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Glee Anselm"
          }
        },
        {
          "name": "Eeth Koth",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Iridonia"
          }
        },
        {
          "name": "Adi Gallia",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Coruscant"
          }
        },
        {
          "name": "Saesee Tiin",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Iktotch"
          }
        },
        {
          "name": "Yarael Poof",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Quermia"
          }
        },
        {
          "name": "Plo Koon",
          "gender": "male",
          "birthYear": "22BBY",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Jedi starfighter"
              }
            ]
          },
          "homeworld": {
            "name": "Dorin"
          }
        },
        {
          "name": "Mas Amedda",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Phantom Menace"
              },
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Champala"
          }
        },
        {
          "name": "Gregar Typho",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Naboo fighter"
              }
            ]
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Cordé",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Cliegg Lars",
          "gender": "male",
          "birthYear": "82BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Tatooine"
          }
        },
        {
          "name": "Poggle the Lesser",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Geonosis"
          }
        },
        {
          "name": "Luminara Unduli",
          "gender": "female",
          "birthYear": "58BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Mirial"
          }
        },
        {
          "name": "Barriss Offee",
          "gender": "female",
          "birthYear": "40BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Mirial"
          }
        },
        {
          "name": "Dormé",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Naboo"
          }
        },
        {
          "name": "Dooku",
          "gender": "male",
          "birthYear": "102BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Serenno"
          }
        },
        {
          "name": "Bail Prestor Organa",
          "gender": "male",
          "birthYear": "67BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Alderaan"
          }
        },
        {
          "name": "Jango Fett",
          "gender": "male",
          "birthYear": "66BBY",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Concord Dawn"
          }
        },
        {
          "name": "Zam Wesell",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Zolan"
          }
        },
        {
          "name": "Dexter Jettster",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Ojom"
          }
        },
        {
          "name": "Lama Su",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Kamino"
          }
        },
        {
          "name": "Taun We",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Kamino"
          }
        },
        {
          "name": "Jocasta Nu",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Coruscant"
          }
        },
        {
          "name": "R4-P17",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Wat Tambor",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Skako"
          }
        },
        {
          "name": "San Hill",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Muunilinst"
          }
        },
        {
          "name": "Shaak Ti",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Shili"
          }
        },
        {
          "name": "Grievous",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Belbullab-22 starfighter"
              }
            ]
          },
          "homeworld": {
            "name": "Kalee"
          }
        },
        {
          "name": "Tarfful",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Kashyyyk"
          }
        },
        {
          "name": "Raymus Antilles",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "A New Hope"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Alderaan"
          }
        },
        {
          "name": "Sly Moore",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Attack of the Clones"
              },
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Umbara"
          }
        },
        {
          "name": "Tion Medon",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "Revenge of the Sith"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "Utapau"
          }
        },
        {
          "name": "Finn",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Rey",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Poe Dameron",
          "gender": "male",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "X-wing"
              }
            ]
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "BB8",
          "gender": "none",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        },
        {
          "name": "Captain Phasma",
          "gender": "female",
          "birthYear": "unknown",
          "filmConnection": {
            "films": [
              {
                "title": "The Force Awakens"
              }
            ]
          },
          "starshipConnection": {
            "starships": []
          },
          "homeworld": {
            "name": "unknown"
          }
        }
      ]
    }
  }
}

# Task 13:Link Characters with Their Planets 
# Request 

{
  allPeople (first: 5) {
    people {
      name 
      homeworld {
        name
        population
      }
    }
  }
}


# Response 

{
  "data": {
    "allPeople": {
      "people": [
        {
          "name": "Luke Skywalker",
          "homeworld": {
            "name": "Tatooine",
            "population": 200000
          }
        },
        {
          "name": "C-3PO",
          "homeworld": {
            "name": "Tatooine",
            "population": 200000
          }
        },
        {
          "name": "R2-D2",
          "homeworld": {
            "name": "Naboo",
            "population": 4500000000
          }
        },
        {
          "name": "Darth Vader",
          "homeworld": {
            "name": "Tatooine",
            "population": 200000
          }
        },
        {
          "name": "Leia Organa",
          "homeworld": {
            "name": "Alderaan",
            "population": 2000000000
          }
        }
      ]
    }
  }
}

# Task 13;Vehicles, Their Pilots, and Pilots' Species 
# Request 

{
  allVehicles (first: 3) {
    vehicles {
      name 
      pilotConnection {
        pilots {
          name 
          species {
            name
          }
        }
      }
    }
  }
}

# Reponse 

{
  "data": {
    "allVehicles": {
      "vehicles": [
        {
          "name": "Sand Crawler",
          "pilotConnection": {
            "pilots": []
          }
        },
        {
          "name": "T-16 skyhopper",
          "pilotConnection": {
            "pilots": []
          }
        },
        {
          "name": "X-34 landspeeder",
          "pilotConnection": {
            "pilots": []
          }
        }
      ]
    }
  }
}

# Task 14:Films and Their Associated Entities 
# Request 

{
  allFilms {
    films {
      title
      characterConnection {
        characters {
          name
        }
      }
      planetConnection {
        planets {
          name
        }
      }
      starshipConnection {
        starships {
          name
        }
      }
    }
  }
}

# Response

{
  "data": {
    "allFilms": {
      "films": [
        {
          "title": "A New Hope",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "R5-D4"
              },
              {
                "name": "Biggs Darklighter"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Greedo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Jek Tono Porkins"
              },
              {
                "name": "Raymus Antilles"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Tatooine"
              },
              {
                "name": "Alderaan"
              },
              {
                "name": "Yavin IV"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "CR90 corvette"
              },
              {
                "name": "Star Destroyer"
              },
              {
                "name": "Sentinel-class landing craft"
              },
              {
                "name": "Death Star"
              },
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "Y-wing"
              },
              {
                "name": "X-wing"
              },
              {
                "name": "TIE Advanced x1"
              }
            ]
          }
        },
        {
          "title": "The Empire Strikes Back",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "IG-88"
              },
              {
                "name": "Bossk"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Lobot"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Hoth"
              },
              {
                "name": "Dagobah"
              },
              {
                "name": "Bespin"
              },
              {
                "name": "Ord Mantell"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Star Destroyer"
              },
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "Y-wing"
              },
              {
                "name": "X-wing"
              },
              {
                "name": "Executor"
              },
              {
                "name": "Rebel transport"
              },
              {
                "name": "Slave 1"
              },
              {
                "name": "Imperial shuttle"
              },
              {
                "name": "EF76 Nebulon-B escort frigate"
              }
            ]
          }
        },
        {
          "title": "Return of the Jedi",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Wedge Antilles"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Lando Calrissian"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Mon Mothma"
              },
              {
                "name": "Arvel Crynyd"
              },
              {
                "name": "Wicket Systri Warrick"
              },
              {
                "name": "Nien Nunb"
              },
              {
                "name": "Bib Fortuna"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Tatooine"
              },
              {
                "name": "Dagobah"
              },
              {
                "name": "Endor"
              },
              {
                "name": "Naboo"
              },
              {
                "name": "Coruscant"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "CR90 corvette"
              },
              {
                "name": "Star Destroyer"
              },
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "Y-wing"
              },
              {
                "name": "X-wing"
              },
              {
                "name": "Executor"
              },
              {
                "name": "Rebel transport"
              },
              {
                "name": "Imperial shuttle"
              },
              {
                "name": "EF76 Nebulon-B escort frigate"
              },
              {
                "name": "Calamari Cruiser"
              },
              {
                "name": "A-wing"
              },
              {
                "name": "B-wing"
              }
            ]
          }
        },
        {
          "title": "The Phantom Menace",
          "characterConnection": {
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Jabba Desilijic Tiure"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Qui-Gon Jinn"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Finis Valorum"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Roos Tarpals"
              },
              {
                "name": "Rugor Nass"
              },
              {
                "name": "Ric Olié"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Sebulba"
              },
              {
                "name": "Quarsh Panaka"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Darth Maul"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Ratts Tyerel"
              },
              {
                "name": "Dud Bolt"
              },
              {
                "name": "Gasgano"
              },
              {
                "name": "Ben Quadinaros"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Yarael Poof"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Tatooine"
              },
              {
                "name": "Naboo"
              },
              {
                "name": "Coruscant"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Republic Cruiser"
              },
              {
                "name": "Droid control ship"
              },
              {
                "name": "Naboo fighter"
              },
              {
                "name": "Naboo Royal Starship"
              },
              {
                "name": "Scimitar"
              }
            ]
          }
        },
        {
          "title": "Attack of the Clones",
          "characterConnection": {
            "characters": [
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Boba Fett"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Jar Jar Binks"
              },
              {
                "name": "Watto"
              },
              {
                "name": "Shmi Skywalker"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Mas Amedda"
              },
              {
                "name": "Gregar Typho"
              },
              {
                "name": "Cordé"
              },
              {
                "name": "Cliegg Lars"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Barriss Offee"
              },
              {
                "name": "Dormé"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "Jango Fett"
              },
              {
                "name": "Zam Wesell"
              },
              {
                "name": "Dexter Jettster"
              },
              {
                "name": "Lama Su"
              },
              {
                "name": "Taun We"
              },
              {
                "name": "Jocasta Nu"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Wat Tambor"
              },
              {
                "name": "San Hill"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Sly Moore"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Tatooine"
              },
              {
                "name": "Naboo"
              },
              {
                "name": "Coruscant"
              },
              {
                "name": "Kamino"
              },
              {
                "name": "Geonosis"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Slave 1"
              },
              {
                "name": "Droid control ship"
              },
              {
                "name": "Naboo fighter"
              },
              {
                "name": "J-type diplomatic barge"
              },
              {
                "name": "AA-9 Coruscant freighter"
              },
              {
                "name": "Jedi starfighter"
              },
              {
                "name": "H-type Nubian yacht"
              },
              {
                "name": "Republic Assault ship"
              },
              {
                "name": "Solar Sailer"
              }
            ]
          }
        },
        {
          "title": "Revenge of the Sith",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "C-3PO"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Darth Vader"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Owen Lars"
              },
              {
                "name": "Beru Whitesun lars"
              },
              {
                "name": "Obi-Wan Kenobi"
              },
              {
                "name": "Anakin Skywalker"
              },
              {
                "name": "Wilhuff Tarkin"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Yoda"
              },
              {
                "name": "Palpatine"
              },
              {
                "name": "Nute Gunray"
              },
              {
                "name": "Padmé Amidala"
              },
              {
                "name": "Ayla Secura"
              },
              {
                "name": "Mace Windu"
              },
              {
                "name": "Ki-Adi-Mundi"
              },
              {
                "name": "Kit Fisto"
              },
              {
                "name": "Eeth Koth"
              },
              {
                "name": "Adi Gallia"
              },
              {
                "name": "Saesee Tiin"
              },
              {
                "name": "Plo Koon"
              },
              {
                "name": "Poggle the Lesser"
              },
              {
                "name": "Luminara Unduli"
              },
              {
                "name": "Dooku"
              },
              {
                "name": "Bail Prestor Organa"
              },
              {
                "name": "R4-P17"
              },
              {
                "name": "Shaak Ti"
              },
              {
                "name": "Grievous"
              },
              {
                "name": "Tarfful"
              },
              {
                "name": "Raymus Antilles"
              },
              {
                "name": "Sly Moore"
              },
              {
                "name": "Tion Medon"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Tatooine"
              },
              {
                "name": "Alderaan"
              },
              {
                "name": "Dagobah"
              },
              {
                "name": "Naboo"
              },
              {
                "name": "Coruscant"
              },
              {
                "name": "Utapau"
              },
              {
                "name": "Mustafar"
              },
              {
                "name": "Kashyyyk"
              },
              {
                "name": "Polis Massa"
              },
              {
                "name": "Mygeeto"
              },
              {
                "name": "Felucia"
              },
              {
                "name": "Cato Neimoidia"
              },
              {
                "name": "Saleucami"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "CR90 corvette"
              },
              {
                "name": "Droid control ship"
              },
              {
                "name": "Jedi starfighter"
              },
              {
                "name": "Trade Federation cruiser"
              },
              {
                "name": "Theta-class T-2c shuttle"
              },
              {
                "name": "Republic attack cruiser"
              },
              {
                "name": "Naboo star skiff"
              },
              {
                "name": "Jedi Interceptor"
              },
              {
                "name": "arc-170"
              },
              {
                "name": "Banking clan frigte"
              },
              {
                "name": "Belbullab-22 starfighter"
              },
              {
                "name": "V-wing"
              }
            ]
          }
        },
        {
          "title": "The Force Awakens",
          "characterConnection": {
            "characters": [
              {
                "name": "Luke Skywalker"
              },
              {
                "name": "R2-D2"
              },
              {
                "name": "Leia Organa"
              },
              {
                "name": "Chewbacca"
              },
              {
                "name": "Han Solo"
              },
              {
                "name": "Ackbar"
              },
              {
                "name": "Finn"
              },
              {
                "name": "Rey"
              },
              {
                "name": "Poe Dameron"
              },
              {
                "name": "BB8"
              },
              {
                "name": "Captain Phasma"
              }
            ]
          },
          "planetConnection": {
            "planets": [
              {
                "name": "Jakku"
              }
            ]
          },
          "starshipConnection": {
            "starships": [
              {
                "name": "Millennium Falcon"
              },
              {
                "name": "X-wing"
              }
            ]
          }
        }
      ]
    }
  }
}