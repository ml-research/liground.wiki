# LiGround - Wiki
## Components Overview:
* [Components Tree](#ComponentsTree)
* [src Folder Structure](#srcFolderStructure)
### All Components:
1. [AnalysisEvalRow](#AnalysisEvalRow)
2. [Analysishead](#Analysishead)
3. [AnalysisView](#AnalysisView)
4. [BoardStyleSelector](#BoardStyleSelector)
5. [ChessGround](#ChessGround)
6. [ChessPocket](#ChessPocket)
7. [DarkModeSwitch](#DarkModeSwitch)
8. [EngineConsole](#EngineConsole)
9. [EngineModal](#EngineModal)
10. [EngineSelect](#EngineSelect)
11. [EngineStats](#EngineStats)
12. [EvalBar](#EvalBar)
13. [EvalPlot](#EvalPlot)
14. [EvalPlotButton](#EvalPlotButton)
15. [GameBoards](#GameBoards)
16. [GameInfo](#GameInfo)
17. [JumpButtons](#JumpButtons)
18. [LandingPage](#LandingPage)
19. [MenuBar](#MenuBar)
20. [Mode960](#Mode960)
21. [MoveHistoryNode](#MoveHistoryNode)
22. [PgnBrowser](#PgnBrowser)
23. [PieceStyleSelector](#PieceStyleSelector)
24. [PlayerInfo](#PlayerInfo)
25. [PromotionalModal](#PromotionalModal)
26. [PVLines](#PVLines)
27. [RoundedSwitch](#RoundedSwitch)
28. [SettingsTab](#SettingsTab)

## ComponentsTree
Components Tree:
![LiGround Component Tree](https://github.com/LeifLion/LeifLiGroundWiki/blob/main/LiGround%20Tree.PNG)
## srcFolderStructure
src Folder Structure:
![LiGround src Folder structure](https://github.com/LeifLion/LeifLiGroundWiki/blob/main/LiGround%20src%20Folder%20structure.PNG)

Component Tree and src Folder structure raw draw.io file:
[Component Tree and src Folder structure](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=LiGround%20Program%20Overview.drawio#R7V1bd5vGFv41fjSLmYEBHn1JmnY1XW59TtL2pQtLWKZBQgdwbPfXn0ECWWJvSYC4bKjykEQjQNK375eZfSFu5q8%2FRO7y6XM49YILrk9fL8TtBefcNgz1T7rytl5hJs9WZpE%2FzdbeF%2B79f7xsUc9Wn%2F2pF%2B9cmIRhkPjL3cVJuFh4k2RnzY2i8GX3sscw2P3UpTvzwML9xA3g6ld%2FmjytV21uva9%2F8vzZU%2F7JTDrrd%2BZufnH2S%2BIndxq%2BbC2JDxfiJgrDZP2%2F%2BeuNF6To5bis7%2Fu4593NF4u8RVLmhpA9%2FjiffP50%2Bfar9cvn5PLt6vH1ktvrx3x3g%2BfsF0%2Bn2fdN3nIQZlH4vISfl32F716UeK8YNdyH%2FAnvP1ixihfOvSR6U9dldxkZRBmTiOzlyzvg6gnZ4tMW2naOrZtRebZ59DsQ6j8ZFlVwcQAuABUFymLqpU9hF%2BL65clPvPulO0nffVHSoNaeknmQve1Gk4y5pXoFsTxMnSLCEMkescrJtYVVHE0AXOoXJLuYxEkUfvNuwiCM1MoiXKgrrx%2F9ICgsuYE%2FW6iXE4WWp9avUzx8JaNX2RtzfzpNPwYlwjuZ9FaQz94VpqMxe4ePdU1ngJOZYTNNCkggw9Ec53QSXQbOBzdJbj7aU%2FYUm48%2FXf3y5yWXx9l5LeS7BLjg4uPqTwPIVdYK1q5WMKFWYAbC6Ew2wOg4ilarSqE88IdpXElZdA0htDdz118MRlmcinzuGHHNloCdHUPL7c42NZpQ3Pj3hkbOV7%2F%2BVZt637W%2F46Z429Qx5r51JG4JG4KYKYhNixk8%2F1vuaBNDKWddcJOZum47dq6QtyWDKXLsPAKSRkjN0h3bstSDhGE5RkuUQkzsmlIjp5KT2kQpbJ2bghkmc6hQCTV9DBDpZY%2BV7dqUblzqDfdDIB3Ma7SM1jzsVm1pSYT3RTCHTSaOlEh5detPS7gJgJv6jVMvUrZuKEb0RFLkDjfTNb7D1bi%2FzS1HMxGzKlr0twVUBXs0wcn%2BdmNBOJN2QUnYiJYwMXdRb8tDEe1qiRM9blFPfXQMIVQYcRJG3mC0xanQ5ybQ0AzEfdCZpnNIj9Z8bmEAcniLmb%2FwYmK%2BXHWEGdO4uaNBkESeUseaCfFuws3AfwYMOIeniYXVvyZuNyF6qiaulSjtGEIDBnEKsWRAjtup2NNSxQZ00igG1dXxJamIjRKuHHlFjOWgMSUiWGswQneOkB7eEPl0PdwihPtcsGHr4QrYb%2Blh27Ec02G2kJbY1RmrBKkl1BWGJXWhS2ZZe5S2bug2k4JLE6lrcaY5qRa3hWVK9WmirSSpaQK6TiNfwUFMoVcnFFToWAKvY4VuwpriWoy0lzD6NkrUN75hn7DDIiRFr6URuCUBuGH8GK%2FyrSPEe%2BNq94i3A40zgJmam3i8uCIdxMPZLDYPIrSETfFqA07ihsSVnMSuIYTWbRLOl8q7WyRQ8AflKFbAP3%2FXFpqAzp%2FgQst7YnY8vhYrKxKy9tXCDd5iP%2F6g1n4LX7Tvz9CT71EzV4e7RD9k12pZQnHIYf%2FkudPxYe4QwBx6ejnmX3xvhHzOsPRK16BDf%2B86dKPpfYrxvRcotyCMxgf9pt%2B%2BT%2BhhieHmyYvjH1bIjhBzrKrTMeb5VyhifhdOvnnJ%2BDAXBGypBesOt270Ld08c%2F%2FiJ5OnEcJOwJxaHMD%2BYZWvugkXcRh440PdIGBPLVivWKOu2N0Nxoe5ScCQWjCHssZ87b%2BMEHQKlhQGphnoiZvE48NcUrCkMCpNkwAKq%2BHjLRyhkSviWzAkTQG%2FC8IRaBWIOAWvBcajOeLXz0kSLsaIO4VEgAWj0R%2FcubdKBoxAnUPQKaQAbBiOpqD%2FuHgMRwk5Ab%2FFhtHo38%2Fz5Vq5jJLRKeQAbBiM%2Fuwupv5idufORhCKIqgTMKY2DEY%2Fu4vnkfqLFMJ%2FG4aiaZ7LkfoYEacQ%2FNswDv0cfvc%2B%2Bemun7dfFPijRJ6CJYXR6N1scZ2eQeSNUsFQSAHYMCK9873v3sjqdaaRdmvpmz9s17YSoAOMU%2B8C982LxuG7H8afgmsDw9W7KJyHiR8uRpJqP0wDCjkDB4avd19%2BXm3uHDn6FJIHDoxkf1sjPJay6hEaEPCBHBjX3ntJouLa%2BD%2Fuw9gpQCGzIKEOApBXb6CuBl8LHdQd79WVJQ7w6K%2BDekNjytud5cEUF0BzUC3UFQhAa8%2BzhBmw%2B7c48eapmx7N3dRdpKalq4NNcgM0Q1phGtDM7W5tsYqdFhBHhyNqRVrtwVhih1B%2FqvmdypV0c%2BcgwiyhG8fe0Le2VEE%2Ff9fUte0NzLq1w%2FDpLmhbtzhzmKMzoUvbsYEISJYeMbbeRG1IJz8rZUetWNrqGENpM%2BY4PD%2FYqnnKljkyqyH%2Fbz%2FapzqA2Mlj3R5Uy5BzsyipmQ2ZKZ%2F2y5DTrtznqR8OXMtUAJ%2FUgb9MQLV%2F4y6T58jT5kvRFH9jTt%2B1aQnntlWMR3XiLxOwmpTW8cZPJ7Jn%2FuK%2Fv51zjTq2txQMLu2TjVjNo426BhEa3Mdw8DvWq4BPy%2BAa0OAG%2FiTdYaet%2F34JHx8b4%2FNGFHqNk0RGZXgNaHjnruJ03w2mXqxY3Fe6Nr588R5Syfo3EHBgFhnZ0zoAi7xRQvtDYEMgxkS0dgQKQzaqUrLIGzpXssidgwj9Q3%2Fuzryhm%2BQK6Oe55KOJNkMq%2FSCU%2BnEMZhkGTLRx%2B2iiLc3qW45pcsNSn6LoLduibIeV1v1oV9czxzP6qNMqWisUMtrFVlaz2to1iFDPZAfLD1zR1Ki10vD9kaOqVj7%2FX9kxmfH3WVNs3ojfWKPOWvAbnR3NIgp%2BPzOgpqHkNyJnXE0i9583N3K15WLctLKLtCJOKtj1HSfh5NujHz%2F99aDWRk8wJpgmjS2KEScYcozqhmDL52gZjIVkcgvw3XGwrChkxEkGO8o3JBsJrfaLFzBetGlltjJvrO1QpEQk0m3LIjOhE90UmzcRiZj7%2Broo9X0yExZy3OzcSgDmsEKRCvjTavtkJqwLPbjR5ZP67CD9fHIKvTrUNJs%2BjRIzw%2BklowvlYWxfM8eGoLaoVYwSg9z6LA9be7A%2FqJo7BxH6dPOpf7mqaA1cN1cgQM7kXJOm2PoDtYUwNOnASzrS2TC%2FjBQitbm%2F0CZxq8MoqpcgKxODHVfdFiIrLXbrw2yQNvOTb563bBPqdHJ0W%2F3meR2mWGk0%2BzeTyMFyq1zpbH32MzX%2BPh10hu1x6xx1aFMV0l%2FcKB4h4pzA8CaGnCo39ef2qz1GwAmMb2LIiXIKcOfVGSHggsD8JoacJ7cCnOljRBzrm%2B0ccZi0CsJZSC6kPx1uo1ujiW%2BtJDjAvdIe0P0uuHRACsXs9mgb%2FIfAOvqIEZcUeHzfaM9xIk6Ax%2Fm%2BqZ4eLcB55WHkdqHOtttarALe3d5iMoW26de%2FLhdecCvMf95i48q5cn796RL6Nj97s3QcKKBR%2FOLPA3eVDYPQVmZbQxaiR%2ByIFAPbQ85EAyyLYgG18kdf%2FXquX%2FXEsAcpVkFDaFbBBmLqAduu3xbSUBtnSF8PGmluC%2BBu9A01MnIvvUXpYH3iBoFCluvPy3RpscZfuvMU1cVDvNxAtUUPpRuuoih8Ua8egnDyTV2jljLUmVy%2FVNRMSaLvUmc3De69%2Bsnv2Tvp%2F%2F9I15WJWr%2B6fd267PYtf7FQkPy%2B%2FWLrrvTl%2B22rV%2Fl91Qgeh8%2FRxDtwXUbixI1m3qHnZWzuTWdeGfa51DUdSdnnrBF5gZv437cfhfNL9gF3oa9%2B7bvGNQFzFvcIrH94dt8734FHcfgou%2FCoNTYHHpVfGD4%2Bxt7ONSs236BTn%2FNhKpDOXNXKqsUsZlvN%2FHDAbnw8FGGY%2BiMyQrUyvKLojlCAN69R0xuXWqOVoQiwYREAGHq%2FpEajVoZZ2hRRhtk8GlNQq%2Ft3OkV4YXMajYGn1WNCijoYJkfJjDatEQmShHjfnMH%2Bx5hWR1hQ9NOQ7CeNkaXV8XVIOmrIEEEa40mrA2wXbRwOcEudSzi8yMRAEoNIT%2FfPCIALg7j%2BJ46eHr9R8Mw4jN8IzBatrhJ0im4vh7EbmTGilSG2i34ZCYRh3EZiXujpYZswCaALwzYCg0EbSOxQcMg4jNpojABtQPmSwBeGbDSGfZ6cc0AndXSNLnJQau9DPU9GloTShYFa%2F8M7T3d2LUYAWhik0ZnSWV3tGuUitY4xhrEaiXmc1T0yBjaPEHB4BYzXSE3ePL1oTAJlGLiRmKvZgOtLQQ8j0zLIjM08PXKjoIWRORr9z8Q8PeVAAloYt1EZeHm68iWhHWDgRmOaZQO1TBLGDYZuANDGOyjfuyb%2F2HrnWAfle9PkH9nTD3VQrg9K%2BJohyw%2FR8Gj7ZB7fHu2fzNMMRxsoW2iXZLqxy16b%2BLVqtyQDkbBeeNKeZsmmGiFFiYNGzkzJh8CUTBR7%2BZmQNfmSgy0Ydjm%2BVIzivm1dtkwviPd%2Fay6LopRZwr0SA2Rv9wb1n%2FV3aFZMYHR9wWWQnhiTzkW4SM8cyk2Z%2FN9zmKz4TUw8Z3XswPuSnGX%2Fru59yBdWxlV3l8q%2BqUc9uVGK2foa9X0fiveptfXH5stFiQ0Cfxl7x21yE8ZWtwtcZ2PeYt6wum1qzbZMrQGj9RbINX8OEj8FfhX%2BD4VehlkQbUfvnVww7G%2FRCNU0KHWMV6NGyClrhHh%2FRoizouNdfEZpzwgxZ2BTSlNGiNkFo2KIw1YImK3CDe1YoTLT1%2F71csKGICcYdxtFF6u0s2YhDysZR1QVFYMPQ1JKjNc7S0rpsKZPSeEIczt1JcVGHsZOlZSmY3JkrOGZefcV5Ggzr4D8ZhY1c2nmdRDmLX6nhtS8ORCHCKasz5KybycjbUkxEEkpauaykiJ0RFJEO5JiGcOQlE6LDwOVFD4ISTERSakbZQssDjHakRSnmLklKiklzrA%2FS8ogvC%2BJSErRDJSWFCwOKZb9GpIUph%2FhfCqi0mnxcKCiwgYhKkgKySzagdKigkQ9RrES2ZSo8IEkpLAC4llU8A4k2qKC5JDMuv0fAgl7Nr1KTYuKNQwHDJkEchaVfSe7HBUV1qeoIBkrs25LikDiHlAyacwBKzB%2BLuClJaVwQ0uSwgcgKYU%2BT103de9xIw0777Db6xsgJ%2BIkOTHKel95PrmfqjkiJ3WrgQJz5VqqBpr6Hp9x35cDeeXCDS3JyRCqgQORkzwn20%2FqSxY7QvLes6pSYmKmqa1iSlUpATnlbqRkCGXHgpR4JjN0HZOSa67rOvS6TpOSvA30eIDSozVRpqPYBqzXlBKJFFJABq0pnwv0wh9zumCarBuv61xKOS4pZQWF9SkoiNsla1fnMberJYMCmrDyoGqvpIAsWeGOliTlXEo5Lin2ACTFQDK6tSWFcawrpqtGFqqiMoRSCmT7OsJTX1TYEGTFKroxsm4dhXGsKaa1Ppai90VUUDotpDRiG%2BqKW31BEaWzw30aFSShK2tvF9mMJt%2FbPdZWGwtRQZHnMkqJPhZjCIKC9LHIun0sjGNdMZ01slAVliHsQOzb%2FeJDsCpMFLcgWnUrKQyN6U9uZGl6u4jkA%2BDdvhU9K9ta0quiR1pLZO2jRbDNTmZbvSViIHG2HEIpsHdhKesV5Q1bfQiLxMKHus0lDAtGQAm%2B5bN4cl%2FpHNoe4k1rCLyJeexF1VuaN21RDG1baudgNjiw%2FVgJDvQUdlKCy9sAzlr8kKSUPUqtV0lBXGxZ22E3sKe1JCxcBw4MUWHpsl7dRBdT90aldPeT05%2BkMG5wrdjYUXvfX%2FEQKGCd2up9yj9o3zcDte3CDS3JyLlSXSL%2FU9b16lFKsJRNLz0djXHmeeNQiXpX2YDV7o8zsR4Kq67%2BRhsySu7bboozrU4LTCiHsfGEq31yJtJmYNWtL5lO0bNoq18UBKvySMoR9ALJLjKOFkfEpPGzSBP3IUj%2Fnb4t3Lk%2FGcphpJLe2bHWEDLEu6rNgIGX1F3FP1jgxW8tqZ%2Bm1HKWPl5MOdvbBjqx8nxIU2rq%2Bn6y%2FPKVL3815Z%2FT0PmvwX9aXGIF8Ma11EQ9yntNDmmnh4iyvrING%2FBBpyoLpR1mYWhrLAE1licm9p6tPLpjltdYh7j7eCpU9KewGDPB7raa6soC6Z2uznSy9A501fAs9InhbVn25T2yL7ajsra9xR7WYnyLctkAt0OS3TRs9MeXtmhKq3bpBFbOm8PiUtOJc1RIzoXYEnnzIWxbYQJTuYPY48VMsF%2B%2B9%2BYzVFhgIfbqIXxO%2FuMuBzd9s%2BcBeyi8Q9hC16EuOsSCxz1J2Z8qQudZ0BqO0bSveS7ylYjhSx%2Bk2Wf9mTlMYwa3TWv9tyjYmbpdgORGVxyk0baJm07vZgMcLw3G0Hc8BBnHdwj7lPr2t%2FMx57TPRqRy%2BMhx0VcvozBN779frgTzSYm0l17xfw%3D%3D))

_The classes: (6) ChessPocket, (7) DarkModeSwitch, (9) Engine Modal, (25) Promotional Modal, (27) RoundedSwitch and (28) SettingsTab are not displayed in the graphic below. They are visualized in their own graphics._

![Component-Overview](https://github.com/LucyLMM/images/blob/main/LiGroundComponents.png)

### AnalysisEvalRow
The AnalysisEvalRow-class is component one on the components-overview.
![AnalysisEvalRow](https://github.com/LucyLMM/images/blob/main/LiGroundAnalysisEvalRow.png)
### Analysishead
The Analysishead-class is component two on the components-overview.
![Analysishead](https://github.com/LucyLMM/images/blob/main/LiGroundAnalysisHead.png)
### AnalysisView
The AnalysisView-class is component three on the components-overview.
![Analysishead](https://github.com/LucyLMM/images/blob/main/LiGroundAnalysisView.png)
### BoardStyleSelector
The BoardStyleSelector-class is component four on the components-overview.
![BoardStyleSelector](https://github.com/LucyLMM/images/blob/main/LiGroundBoardStyleSelector.png)
### ChessGround
The ChessGround-class is component five on the components-overview.
![ChessGround](https://github.com/LucyLMM/images/blob/main/LiGroundChessGround.png)
### ChessPocket
The ChessPocket-class is component six on the components-overview.
![ChessPocket](https://github.com/LucyLMM/images/blob/main/LiGroundChessPocket.png)
### DarkModeSwitch
The DarkModeSwitch-class is component seven on the components-overview.
![DarkModeSwitch](https://github.com/LucyLMM/images/blob/main/LiGroundDarkModeSwitch.png)
### EngineConsole
The EngineConsole-class is component eight on the components-overview.
![EngineConsole](https://github.com/LucyLMM/images/blob/main/LiGroundEngineConsole.png)
### EngineModal
The EngineModal-class is component nine on the components-overview.
![EngineModal](https://github.com/LucyLMM/images/blob/main/LiGroundEngineModal.png)
### EngineSelect
The EngineSelect-class is component ten on the components-overview.
![EngineSelect](https://github.com/LucyLMM/images/blob/main/LiGroundEngineSelect.png)
### EngineStats
The EngineStats-class is component eleven on the components-overview.
![EngineStats](https://github.com/LucyLMM/images/blob/main/LiGroundEngineStats.png)
### EvalBar
The EvalBar-class is component twelve on the components-overview.
![EvalBar](https://github.com/LucyLMM/images/blob/main/LiGroundEvalBar.png)
### EvalPlot
The EvalPlot-class is component 13 on the components-overview.
![EvalPlot](https://github.com/LucyLMM/images/blob/main/LiGroundEvalPlot.png)
### EvalPlotButton
The EvalPlotButton-class is component 14 on the components-overview.
![EvalPlotButton](https://github.com/LucyLMM/images/blob/main/LiGroundEvalPlotButton.png)
### GameBoards
The GameBoards-class is component 15 on the components-overview.
![GameBoards](https://github.com/LucyLMM/images/blob/main/LiGroundGameBoards.png)
### GameInfo
The GameInfo-class is component 16 on the components-overview.
![GameInfo](https://github.com/LucyLMM/images/blob/main/LiGroundGameInfo.png)
### JumpButtons
The JumpButtons-class is component 17 on the components-overview.
![JumpButtons](https://github.com/LucyLMM/images/blob/main/LiGroundJumpButtons.png)
### LandingPage
The BoardStyleSelector-class is component 18 on the components-overview.
![LandingPage](https://github.com/LucyLMM/images/blob/main/LiGroundLandingPage.png)
### MenuBar
The MenuBar-class is component 19 on the components-overview.
![MenuBar](https://github.com/LucyLMM/images/blob/main/LiGroundMenuBar.png)
### Mode960
The Mode960-class is component 20 on the components-overview.
![Mode960](https://github.com/LucyLMM/images/blob/main/LiGroundMode960.png)
### MoveHistoryNode
The MoveHistoryNode-class is component 21 on the components-overview.
![MoveHistoryNode](https://github.com/LucyLMM/images/blob/main/LiGroundMoveHistoryNode.png)
### PgnBrowser
The PgnBrowser-class is component 22 on the components-overview.
![PgnBrowser](https://github.com/LucyLMM/images/blob/main/LiGroundPgnBrowser.png)
### PieceStyleSelector
The PieceStyleSelector-class is component 23 on the components-overview.
![PieceStyleSelector](https://github.com/LucyLMM/images/blob/main/LiGroundPieceStyleSelector.png)
### PlayerInfo
The PlayerInfo-class is component 24 on the components-overview.
![PlayerInfo](https://github.com/LucyLMM/images/blob/main/LiGroundPlayerInfo.png)
### PromotionalModal
The PromotionalModal-class is component 25 on the components-overview.
![PromotionalModal](https://github.com/LucyLMM/images/blob/main/LiGroundPromotionalModal.png)
### PVLines
The PVLines-class is component 26 on the components-overview.
![PVLines](https://github.com/LucyLMM/images/blob/main/LiGroundPVLines.png)
### RoundedSwitch
The RoundedSwitch-class is component 27 on the components-overview.
![RoundedSwitch](https://github.com/LucyLMM/images/blob/main/LiGroundRoundedSwitch.png)
### SettingsTab
The SettingsTab-class is component 28 on the components-overview.
![SettingsTab](https://github.com/LucyLMM/images/blob/main/LiGroundSettingsTab.png)