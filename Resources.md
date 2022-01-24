Here is a list of useful resources to draw the ideas from. Also, see a [list of chess-related repositories on GitHub](https://github.com/stars/kirillbobyrev/lists/chess).

## Web pages

- [ ] [Chess Programming Wiki](https://www.chessprogramming.org/Main_Page)
- [ ] [Bruce Moreland articles](https://web.archive.org/web/20071026090003/http://www.brucemo.com/compchess/programming/index.htm)
- [ ] [Robert Hyatt articles](https://web.archive.org/web/20110629052846/http://www.cis.uab.edu/hyatt/pubs.html)

## Papers

- [ ] [Pruning Game Tree by Rollouts](https://www.microsoft.com/en-us/research/wp-content/uploads/2014/11/huang_rollout.pdf)
- [ ] [A Rollout-Based Search Algorithm Unifying MCTS and Alpha-Beta]()
- [ ] [Thinking Fast and Slow with Deep Learning and Tree Search](https://arxiv.org/abs/1705.08439v4)
- [ ] [Dual Monte Carlo Tree Search](https://arxiv.org/abs/2103.11517v2)
- [ ] [Watch the Unobserved: A Simple Approach to Parallelizing Monte Carlo Tree Search](https://arxiv.org/abs/1810.11755v5)
- [ ] [On Effective Parallelization of Monte Carlo Tree Search](https://arxiv.org/abs/2006.08785v2)
- [ ] [Learning to Search with MCTSnets](https://arxiv.org/abs/1802.04697v2)
- [ ] [Monte Carlo Tree Search: A Review of Recent Modifications and Applications](https://arxiv.org/abs/2103.04931)
- [ ] [Temporal difference learning and TD-Gammon](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=5_UCvUgAAAAJ&alert_preview_top_rm=2&citation_for_view=5_UCvUgAAAAJ:4DMP91E08xMC)
- [ ] [TD-Gammon, a self-teaching backgammon program, achieves master-level play](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=5_UCvUgAAAAJ&alert_preview_top_rm=2&citation_for_view=5_UCvUgAAAAJ:ZHo1McVdvXMC)
- [ ] [A Survey of Monte Carlo Tree Search Methods](https://ieeexplore.ieee.org/document/6145622)

## Engines with papers and code

### Popular and influential ones

- [ ] [Stockfish](https://github.com/official-stockfish/Stockfish)
  - [ ] [Stockfish Evaluation Guide](https://hxim.github.io/Stockfish-Evaluation-Guide/)
- [ ] [Leela Chess 0 (lc0)](https://lczero.org/) (as an Open Source version of Alpha Go Zero)
  - [ ] [Mastering the Game of Go with Deep Neural Networks and Tree Search (_The Alpha Go Paper_)](http://airesearch.com/wp-content/uploads/2016/01/deepmind-mastering-go.pdf)
  - [ ] [Alpha Go Zero Cheat Sheet](https://adspassets.blob.core.windows.net/website/content/alpha_go_zero_cheat_sheet.png)
  - [ ] [Mastering the game of Go without human knowledge (_The Alpha Go Paper_)](https://discovery.ucl.ac.uk/id/eprint/10045895/1/agz_unformatted_nature.pdf)
- [ ] [Ceres](https://github.com/dje-dev/Ceres)
- [ ] [Maia](https://github.com/CSSLab/maia-chess)
  - [ ] [Aligning Superhuman AI with Human Behavior: Chess as a Model System](https://arxiv.org/abs/2006.01855)
- [ ] [Crazy Ara](https://github.com/QueensGambit/CrazyAra)
  - [ ] [Improving AlphaZero Using Monte-Carlo Graph Search](https://ojs.aaai.org/index.php/ICAPS/article/view/15952)
  - [ ] [Learning to play the Chess Variant Crazyhouse above World Champion
    Level with Deep Neural Networks and Human
    Data](https://www.frontiersin.org/articles/10.3389/frai.2020.00024/full)
  - [ ] [Assessing Popular Chess Variants Using Deep Reinforcement Learning](https://ml-research.github.io/papers/gehrke2021assessing.pdf)
  - [ ] [Deep Reinforcement Learning for Crazyhouse](https://ml-research.github.io/papers/czech2019deep.pdf)
- [ ] [Ethereal](https://github.com/AndyGrant/Ethereal)
  - [ ] [Tuning](https://github.com/AndyGrant/Ethereal/blob/master/Tuning.pdf)
- [ ] [Slow Chess]()
  - [ ] [Strength](http://www.3dkingdoms.com/chess/strength.htm)
  - [ ] [Implementation](http://www.3dkingdoms.com/chess/implementation.htm)
  - [ ] [Automatic Tuning & Learning for Slow Chess Blitz Classic](http://www.3dkingdoms.com/chess/learning.html)
- [ ] [rustic](https://github.com/mvanthoor/rustic)
  - [ ] [Rustic Book](https://rustic-chess.org/front_matter/title.html)

---

- [ ] [shakmaty](https://github.com/niklasf/shakmaty) is not a chess engine but an implantation of most important routines in Rust. A good reference to compare my imlpementations to.
- [ ] [Walleye](https://github.com/MitchelPaulin/Walleye/tree/main/src) is a medium-strength chess engine in Rust with a good implementation.
- [ ] [Very fast move generator in Rust](https://github.com/jordanbray/chess)
- [ ] [Pleco](https://github.com/sfleischman105/Pleco)

### Go Engines

- [ ] [KataGo](https://github.com/lightvector/KataGo)
  - [ ] [Accelerating Self-Play Learning in Go](https://arxiv.org/abs/1902.10565)

## Testing environments

These environments can be used to estimate Pabi performance (ELO) and see it play agains other engines.

- [CCRL](http://ccrl.chessdom.com/)
  - [Blitz (2'+1")](http://ccrl.chessdom.com/ccrl/404/)
  - [40/15 time forrmat](http://ccrl.chessdom.com/ccrl/4040/)
- [The Chess.com Computer Chess Championship (CCCC)](https://www.chess.com/computer-chess-championship)
  - [Information about CCCC](https://www.chess.com/news/view/announcing-the-new-computer-chess-championship)
- [TCEC](https://tcec-chess.com/)

## Training games

- [CCRL](http://ccrl.chessdom.com/)
- [Lichess database](https://database.lichess.org/)
   - [Filtered Elite DB](https://lichess.org/team/lichess-elite-database)
- NNUE training data, e.g. [this one on GDrive](https://drive.google.com/corp/drive/folders/1mftuzYdl9o6tBaceR3d_VBQIrgKJsFpl): taken from [Stockfish commit](https://github.com/official-stockfish/Stockfish/commit/f8c779dbe538315aa6f65556d0acf11640558504) after lc0 [blog post](https://lczero.org/blog/2021/06/the-importance-of-open-data/)

## Misc

- [ ] [Chess Engine in C](https://www.youtube.com/playlist?list=PLZ1QII7yudbc-Ky058TEaOstZHVbT-2hg) video series on YouTube