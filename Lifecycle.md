# Home - newly loaded

1. [STORE] Firebase.auth checked, ob ein User da ist, oder nicht. Realtime-DB ist verbunden
    -> 'setInitialized'
2. [HOME] Wenn 'isInitialized' dann 'startup'
-- Games/DB verbinden
-- dann -> 'started'


# MyGame - newly loaded
1. [STORE] Firebase.auth checked, ob ein User da ist, oder nicht. Realtime-DB ist verbunden
    -> 'setInitialized'
2. [MyGame] Wenn 'isInitialized' dann 'startup'
  - Bets/DB verbinden
  - Players/DB verbinden
  - watchdog starten
  - dann -> 'started'

