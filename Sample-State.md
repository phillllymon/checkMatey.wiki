```js
{
    entities: {
        users: {
            3: {
                id: 3,
                username: chessmaster4000,
                rating: 1250
                status: playing
            },
            1: {
                id: 1,
                username: checkyourmate,
                rating: 1150,
                status: waiting
            },
            2: {
                id: 2,
                username: rook2go,
                rating: 1800,
                status: playing
            }
            4: {
                id: 4,
                username: littlepawn500,
                rating: 720,
                status: waiting
            }
        }
        posts: {
            1: {
                id: 1,
                authorId: 2,
                postType: 'plain',
                content: 'Pretty nifty website Parker made here:)'
            },
            2: {
                id: 2,
                authorId: 4,
                postType: 'plain',
                content: 'Uh, are there even any users here?'
            },
            3: {
                id: 3,
                authorId: 3,
                postType: 'game_slice',
                content: 'This opening was nuts. Guy creamed me.',
                gameId: 6,
                startMove: 3,
                endMove: 9
            }
        }
        currentGame: {
            playerWhite: 3,
            playerBlack: 2,
            currentPlayer: white,
            timeBlack: 6:33,
            timeWhite: 2:45,
            gameSoFar: [
            'RNBQKBNRPPPPPPPP--------------------------------pppppppprnbqkbnr',
            'RNBQKBNRPPPPPPPP--------------------p-----------pppp-ppprnbqkbnr',
            'RNBQKBNRPPPP-PPP------------P-------p-----------pppp-ppprnbqkbnr',
            'RNBQKBNRPPPP-PPP------------P-------p--------n--pppp-ppprnbqkb-r',
            'R-BQKBNRPPPP-PPP--N---------P-------p--------n--pppp-ppprnbqkb-r',
            'R-BQKBNRPPPP-PPP--N---------P-----b-p--------n--pppp-ppprnbqk--r',
            'R-BQKBNRPPP--PPP--N--------PP-----b-p--------n--pppp-ppprnbqk--r',
            'R-BQKBNRPPP--PPP--N--------bP-------p--------n--pppp-ppprnbqk--r',
            'R-B-KBNRPPP--PPP--N--------QP-------p--------n--pppp-ppprnbqk--r',
            'R-B-KBNRPPP--PPP--N--------pP----------------n--pppp-ppprnbqk--r'
            ] 
        }
    }
    errors: {
        session: [],
        game: ["game abandoned"]
    }
    session: {
        currentUserId: 3 
    }
}



```