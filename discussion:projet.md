### Modes de communication possibles:
 * i/o en tcp/ip et code exécuté chez les joueurs
 * stdin/stderr et code exécuté sur le serveur

### Modes envisagés:

 * server only

        A <--i/o--> | SERVER  |
                    |   IS    |
        B <--i/o--> | REFEREE |

 * distributed works

        A <--i/o--> |        |
                    | SERVER | <--i/o--> REFEREE
        B <--i/o--> |        |

 * without server

        A <--i/o--> B(REFEREE)
        
        A(REFEREE) <--i/o--> B

### Other:
 * in tcp/ip mode, ratio system so the players stay online
