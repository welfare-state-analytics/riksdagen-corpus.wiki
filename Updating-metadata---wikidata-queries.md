# Procedure

...to not make a mess when updating metadata.

1.    start a fresh branch off dev

2.     requery metadata

    `scripts/wikidata_query.py` and `scripts/wikidata_process.py`


3.    run test.db.py locally

        will find changed wiki_id

        will find edits that conflict with our unit test files (someone edits / deletes iort from wikidata)

        ---> update wiki_ids in unit test files (I will write a script to do this efficiently)
    
        ---> address edits on wikidata

4.    repeat 2 and 3 until test.db.py passes

5.    `redetect.py` to remap speakers to intros in protocols

6.    run `test.mp.py` locally (other tests?)

        ensure that everything looks like it works (no stray wiki IDs that aren't in metadata or whatevr)

7.    save diff to (an untracked) file

        this helped me, when I could search the whole diff to give good answers to those looking at the PR

8.    sample-git-dif on protocols

        mk markdown

9.    git add ONLY sampled protocols

    - commit / push

    - open pr -- post markdown

    ---> unit tests will still fail on remote : is ok

10.    when sampled diffs look ok

      - add /commit /push rest of protocols

      - unit tests should pass on remote --> merge

