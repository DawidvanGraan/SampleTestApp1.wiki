# Yaml Spec

The [Yaml](www.yaml.org) spec doc for the [Deck of Cards API](http://deckofcardsapi.com/). Using the [Swagger Editor](http://editor.swagger.io/#/) you can import the yaml below and make API requests.

```yaml
# Deck of Cards API
swagger: '2.0'
info:
  title: Deck of Cards API
  description: An API for a Deck of Cards
  version: "1.0.0"
# the domain of the service
host: deckofcardsapi.com
# array of all schemes that your API supports
schemes:
  - http
# will be prefixed to all paths
basePath: /api
produces:
  - application/json
paths:
  /deck/new/:
    get:
      summary: Get a new Non Shuffeld Deck from the API to play with.
      description: |
        Add deck_count as a GET or POST parameter to define the number of Decks you want to use. Blackjack typically uses 6 decks. The default is 1.
      parameters:
        - name: deck_count
          in: query
          description: The number of Decks you want to use. Blackjack typically uses 6 decks. The default is 1.
          required: false
          type: number
          format: integer
      tags:
        - New Deck
      responses:
        200:
          description: New Deck Information
          schema:
            $ref: "#/definitions/Deck"
        default:
          description: Unexpected error
          schema:
            $ref: "#/definitions/Error"
  /deck/new/shuffle/:
    get:
      summary: Get a new Shuffeld Deck from the API to play with.
      description: |
        Add deck_count as a GET or POST parameter to define the number of Decks you want to use. Blackjack typically uses 6 decks. The default is 1.
      parameters:
        - name: deck_count
          in: query
          description: The number of Decks you want to use. Blackjack typically uses 6 decks. The default is 1.
          required: false
          type: number
          format: integer
      tags:
        - New Deck
      responses:
        200:
          description: New Deck Information
          schema:
            $ref: "#/definitions/Deck"
        default:
          description: Unexpected error
          schema:
            $ref: "#/definitions/Error"
            
  /deck/{deck_id}/draw/:
    get:
      summary: Draw a Card
      description: Draw a Card for a deck of cards.
      parameters:
        - name: count
          in: query
          description: Defines how many cards to draw from the deck.
          required: true
          type: number
          format: integer
        - name: deck_id
          in: path
          description: Be sure to replace deck_id with a valid deck_id. We use the deck_id as an identifier so we know who is playing with what deck. After two weeks, if no actions have been made on the deck then we throw it away.
          required: true
          type: string
      tags:
        - Draw
      responses:
        200:
          description: An array of price estimates by product
          schema:
            type: array
            items:
              $ref: "#/definitions/Draw"
        default:
          description: Unexpected error
          schema:
            $ref: "#/definitions/Error"
definitions:
  Deck:
    properties:
      success:
        type: boolean
        description: If the query was successful or not.
      deck_id:
        type: string
        description: Unique string to identify the deck.
      shuffled:
        type: boolean
        description: If the Deck is shuffeld.
      remaining:
        type: number
        description: Number of cards remaining in the Deck.
  Card:
    properties:
      image:
        type: string
        description: The URL of the image for the Card.
      value:
        type: string
        description: The value of the Card (ex. KING).
      suit:
        type: string
        description: The suit of the Card (ex. HEARTS).
      code:
        type: string
        description: The code of the Card (ex. KH).
  Draw:
    properties:
      success:
        type: boolean
        description: If the query was successful or not.
      deck_id:
        type: string
        description: The Deck Id.
      remaining:
        type: number
        description: The number of cards remaining the the deck.
      cards:
        type: array
        items:
          $ref: '#/definitions/Card'
  Error:
    properties:
      success:
        type: boolean
      error:
        type: string
```