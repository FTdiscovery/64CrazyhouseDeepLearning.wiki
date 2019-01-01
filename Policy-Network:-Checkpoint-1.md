Checkpoint 1 of the network is saved on January 1st, 10:22:00 AM (GMT +8). It is either the first network of 2019, or the very last network of 2018, depending on your timezone.

Test Accuracy on 100,000 positions played in the month of November, 2018: 48335 correct predictions (48.335%). 


----

The 225 kernels of the first convolutional layer of the residual network can be seen:
![](https://github.com/FTdiscovery/64CrazyhouseDeepLearning/blob/master/Images/Kernels%20in%20Initial%20Convolutional%20Layer.png)

----

Here are a few self-play games of the network. Do note that the first few moves are affected by noise in order to ensure future training/game diversity.

> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "1"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "0-1"]
> [Variant "Crazyhouse"]

> 1. e4 Nf6 2. Nc3 d5 3. exd5 Nxd5 4. Nf3 Nc6 5. d4 Bg4 6. Be2 e6 7. O-O Nxc3 8. bxc3 N@e4 9. Bd2 @h3 10. gxh3 Bxh3 11. N@f4 Bxf1 12. Bxf1 Nxd2 13. Nxd2 B@g5 14. Nh3 Bxd2 15. Qxd2 N@f3+ 16. Kh1 Nxd2 17. @g2 Nxf1 18. Rxf1 @e2 19. Re1 R@f1+ 20. B@g1 Rxe1 21. B@d3 Rxg1+ 22. Nxg1 R@e1 23. Bxe2 Rxg1+ 24. Kxg1 Q@e1+ 25. R@f1 Qxe2 26. R@e1 Qxc2 27. Rxe6+ fxe6 28. @f7+ Kxf7 29. N@e5+ Nxe5 30. dxe5 @e2 31. N@g5+ Ke7 32. @f6+ gxf6 33. exf6+ Kxf6 34. N@e4+ Ke7 35. @f6+ Kd7 36. Re1 R@f1+ 37. Rxf1 exf1=Q+ 38. Kxf1 @e2+ 39. Kg1 e1=Q+ 40. R@f1 Qxf1+ 41. Kxf1 @e2+ 42. Kg1 R@e1# 0-1


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "2"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. c3 d5 2. d4 Nf6 3. Bg5 Bf5 4. e3 Ne4 5. Bh4 Nd7 6. Bd3 Ndf6 7. f3 e6 8. fxe4 dxe4 9. Be2 @d3 10. Bxd3 exd3 11. @e5 B@c2 12. Qd2 Ne4 13. Bxd8 Nxd2 14. Bxc7 Nxb1 15. N@d6+ Bxd6 16. Bxd6 Q@d2+ 17. Kf1 Qxe3 18. Q@e7# 1-0


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "3"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. e4 e5 2. Nf3 Nc6 3. Bc4 Bc5 4. O-O Nf6 5. d3 O-O 6. Bg5 d6 7. Nc3 Bg4 8. Nd5 Nxd5 9. Bxd8 Nf4 10. Bxf7+ Rxf7 11. Q@e8+ B@f8 12. Qxf7+ Kxf7 13. Ng5+ Ke8 14. Qxg4 Nxd8 15. @d7+ Ke7 16. R@e8+ Kf6 17. Qf5# 1-0


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "4"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. e4 e6 2. d4 d5 3. Nc3 Nf6 4. e5 Ne4 5. Bd3 Bb4 6. Ne2 Nc6 7. O-O Bxc3 8. bxc3 N@f5 9. f3 Qh4 10. fxe4 dxe4 11. Bxe4 @f2+ 12. Rxf2 Qxf2+ 13. Kxf2 O-O 14. Bxf5 exf5 15. N@h6+ gxh6 16. N@f6+ Kh8 17. @g7+ Kxg7 18. Nh5+ Kg6 19. Q@g7+ Kxh5 20. B@f3+ @g4 21. Qxg4+ fxg4 22. Bxg4+ Bxg4 23. @f3 B@h4+ 24. @g3 Bxg3+ 25. hxg3 N@h1+ 26. Qxh1+ N@h3+ 27. gxh3 Bxh3 28. N@f4+ Kg5 29. Nxh3+ Kg6 30. N@f4+ Kg7 31. B@f6+ Kg8 32. @g7 Rfe8 33. B@d5 @e6 34. Bxc6 bxc6 35. N@e7+ Rxe7 36. Bxe7 Kxg7 37. Bf6+ Kf8 38. R@h8+ B@g8 39. Rxg8+ Kxg8 40. B@g7 R@f1+ 41. Kxf1 R@d1+ 42. Kf2 B@e1+ 43. Kg2 Q@f2+ 44. Nxf2 Bxf2 45. Q@h8# 1-0


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "5"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "0-1"]
> [Variant "Crazyhouse"]

> 1. d3 d5 2. Nc3 Nf6 3. e4 dxe4 4. dxe4 Qxd1+ 5. Nxd1 Nxe4 6. Bd3 Nd6 7. Nf3 @e4 8. Bxe4 Nxe4 9. O-O @e2 10. Ne3 exf1=Q+ 11. Kxf1 R@h1+ 12. Q@g1 Rxg1+ 13. Nxg1 Q@d1+ 14. Nxd1 B@c4+ 15. @d3 Bxd3+ 16. cxd3 @c2 17. dxe4 cxd1=Q+ 18. R@e1 Qxe1+ 19. Kxe1 N@c2+ 20. Kf1 R@e1# 0-1


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "6"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "0-1"]
> [Variant "Crazyhouse"]

> 1. Nh3 e6 2. c3 d5 3. d4 Nf6 4. Bg5 Be7 5. Nd2 O-O 6. e3 Nbd7 7. Bd3 c5 8. O-O cxd4 9. cxd4 @e4 10. Be2 h6 11. Bh4 Nb6 12. @e5 Nfd7 13. Bxe7 Qxe7 14. B@d6 Qe8 15. Rc1 B@e7 16. Bxe7 Qxe7 17. B@d6 Qe8 18. Bxf8 Nxf8 19. Bh5 B@d3 20. Re1 B@g6 21. Bxg6 Nxg6 22. B@e2 Bxe2 23. Qxe2 B@d3 24. Qxd3 exd3 25. B@f3 B@e4 26. Bxe4 dxe4 27. Nxe4 B@c6 28. B@f3 Bxe4 29. Bxe4 N@e2+ 30. Kh1 Nxc1 31. B@f1 Ne2 32. Bxe2 dxe2 33. Rxe2 R@d1+ 34. B@g1 B@d5 35. Bxg6 fxg6 36. @f3 Bxf3 37. gxf3 @g2+ 38. Kxg2 B@f1+ 39. Kh1 Bxh3 40. @g2 Bxg2+ 41. Kxg2 N@h4+ 42. Kh3 Nxf3 43. N@f4 Nxg1+ 44. Kg2 @f3+ 45. Kg3 Nxe2+ 46. Kh3 Nxf4+ 47. exf4 Q@g2+ 48. Kh4 R@g4# 0-1


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:36"]
> [Round "7"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. Nc3 d5 2. Nf3 Nf6 3. d4 Bf5 4. Bg5 Nbd7 5. e3 e6 6. Bd3 Be7 7. Ne5 O-O 8. Bxf5 exf5 9. Nxd7 Qxd7 10. N@e5 Qe6 11. Bxf6 Bxf6 12. N@f4 Qd6 13. Ncxd5 Qxe5 14. dxe5 Bxe5 15. @e7 Rfe8 16. B@d7 Bxb2 17. Bxe8 Rxe8 18. R@d8 Rxd8 19. exd8=Q+ B@f8 20. Q@e7 B@b4+ 21. Nxb4 B@c3+ 22. Kf1 N@d2+ 23. Kg1 N@g6 24. Qdxf8+ Nxf8 25. Qxf8+ Kxf8 26. R@d8+ Ke7 27. N@d5+ Kxd8 28. B@e7+ Kd7 29. B@b5+ @c6 30. Bxc6+ bxc6 31. Qxd2 Bxd2 32. N@c5+ Ke8 33. @d7# 1-0


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:37"]
> [Round "8"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "0-1"]
> [Variant "Crazyhouse"]

> 1. e3 e6 2. d4 d5 3. Nf3 Nf6 4. Bd3 Be7 5. O-O O-O 6. Ne5 Nbd7 7. Nc3 c5 8. dxc5 Nxe5 9. @d6 Bxd6 10. cxd6 Qxd6 11. B@g3 @e4 12. Nxe4 dxe4 13. Be2 Qxd1 14. Bxd1 @f3 15. Bxe5 fxg2 16. Bxf6 gxf1=Q+ 17. Kxf1 R@h1+ 18. N@g1 Rxg1+ 19. Kxg1 N@h3+ 20. Kh1 Q@g1# 0-1


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:37"]
> [Round "9"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. e4 h5 2. Nc3 Nf6 3. d4 d5 4. exd5 Nxd5 5. Bc4 e6 6. Nf3 Bb4 7. Bd2 Bxc3 8. bxc3 N@e4 9. Bxd5 exd5 10. B@h4 @f6 11. @e5 B@e7 12. exf6 Bxf6 13. Bxf6 Qxf6 14. B@e5 Qg6 15. N@f4 Qf5 16. @d3 Nxd2 17. Qxd2 B@b2 18. Rb1 Bxc3 19. Qxc3 B@a5 20. B@b4 Bxb4 21. Qxb4 B@d6 22. Bxd6 cxd6 23. Qxd6 B@c3+ 24. @d2 Bxd2+ 25. Nxd2 Nd7 26. N@c7+ Kd8 27. Nxa8 Qxf4 28. Qxf4 N@e6 29. B@c7+ Ke7 30. Bd6+ Ke8 31. Q@e7# 1-0


> [Event "Simulated Training Game"]
> [Site "Cozy Computer Lounge"]
> [Date "2019-01-01 12:37"]
> [Round "10"]
> [White "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Black "Network: policy:New Networks/18011810-ckpt9-POLICY;value:New Networks/18011810-VALUE"]
> [Result "1-0"]
> [Variant "Crazyhouse"]

> 1. Nf3 g6 2. d4 Bg7 3. Nc3 d6 4. e4 Nf6 5. h3 O-O 6. Bc4 Nc6 7. O-O h6 8. Be3 Kh7 9. Qd2 Ng8 10. Rad1 e5 11. d5 Nce7 12. Bxh6 Nxh6 13. @g5 Nhg8 14. Nh4 B@f4 15. Qxf4 exf4 16. B@f6 Nxf6 17. gxf6 Bxf6 18. Nf3 @g3 19. fxg3 fxg3 20. N@g5+ Bxg5 21. Nxg5+ Kg7 22. B@f6+ Kh6 23. @g7 @f2+ 24. Rxf2 gxf2+ 25. Kxf2 B@h4+ 26. @g3 Bxg3+ 27. Kxg3 @h4+ 28. Kxh4 N@h5 29. gxf8=Q+ Qxf8 30. R@h7# 1-0