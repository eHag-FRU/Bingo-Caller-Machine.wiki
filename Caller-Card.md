# Description

The master card that keeps track of all the called numbers for the round.


***


   ## Card construction

   The card is a 2D matrix, with five rows and 21 columns.
                 
          B | - - - - - - - - - - - - - - - | 
          I | - - - - - - - - - - - - - - - | 
          N | - - - - - - - - - - - - - - - | 
          G | - - - - - - - - - - - - - - - | 
          O | - - - - - - - - - - - - - - - | 


Once a number is added to the card, it will look something like what is pictured below.

          B| -  -  -  -  -  -  -  -  -  -  -  -  -  -  |
          I| -  -  -  - 21 -  -  -  -  -  -  -  -  -  |
          N| -  -  -  -  -  -  -  -  -  -  -  -  -  -  |
          G| -  -  -  -  -  -  -  -  -  -  -  -  -  -  |
          O| -  -  -  -  -  -  -  -  -  -  -  -  -  -  |

This continues until the card is wiped and restarted.

***
