@startuml

title  __GAME FLOW__\n\n

start
:LAYOUT BOARD; 

:ASSIGN CHARACTERS TO EACH PLAYER;

: SELECT 3 SECRET CARD ;
note left: ( 1 Room, 1 Weapon, 1 Character  )

:DISTRIBUTE REMAINING CARDS;

:PLACE CHARACTERS PAWNS TO CORRESPONDING POINTS;

:PLAY BEGINS WITH MISS SCARLETT;

repeat
:PLAYER GOT CHANCE;
note left: Activity of every player \n will be shown in activity log \n and other player pawns will be moved ,\nif suspected.
        
:USER JOURNEY;

if (IS PLAYER MADE ACCUSATION) then (yes)
  if (IS ACCUSATION CORRECT) then (yes)
     :PLAYER WON THE GAME
    
    secret cards will be shown to the player.
    And in every round player turn will be skipped..;
    
    stop
    
  else (no)
    :PLAYER LOST;
    
  endif
  else (no)
endif

repeat while (CHANCE IS PASSED TO THE NEXT PLAYER)


@enduml
