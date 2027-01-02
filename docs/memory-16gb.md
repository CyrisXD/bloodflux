# Memory on a Mac with 16 GB

macOS lets the GPU of such a Mac use 11.45 GB (`recommendedMaxWorkingSetSize`), and no single buffer over 8.59 GB. With all of
klein loaded, BloodFlux needs about 12.9 GB. The command can therefore paint the *lean* way, with one part of the model in
memory at a time:

1. Load the text model, read up to 32 descriptions, keep what it made of each (15.7 MB for klein, at most 5.2 MB for Z-Image),
   and free the text model.
2. Load the drawing model and the decoder, and paint those pictures. The decoder's working memory is set aside after the last
   drawing step and freed when the picture is done.
3. With more than 32 descriptions, free it all and go back to 1.

It does this by itself when the GPU's room is under 16 GB for klein or 21 GB for Z-Image (so a 24 GB Mac paints Z-Image lean), and says so. `--memory lean` and `--memory full` force one or the
other. The steps are the same code either way, so the same description and seed should give the same picture. The app always
keeps everything loaded.

With descriptions on standard input, lean paints the lines that have come in so far, up to 32 with one load of each model,
and then waits for more. A file or a script that writes many lines at once shares the loads. Lines typed one by one each
get their own, about half a second each here with the model in the disk cache, more from a slow disk; `--memory full` keeps
everything loaded instead.

## The most memory in each stage

**Worked out, not measured:** these are sums of the buffers that the code asks for, in GB (10⁹ bytes), for one 1024 x 1024
picture. The program itself, the tokenizer and Metal's own needs come on top. For comparison, the same sum for klein with
everything loaded is 12.6 GB, where 12.9 GB was measured on an M5 Max.

| stage | what is there | klein | Z-Image |
|---|---|---|---|
| read | text model (27 or 35 layers of 0.202, table 0.778), its working memory 0.048, one result | 6.3 | 7.9 |
| load | drawing model (4.07 or 6.30), decoder 0.10, buffer for reading files 0.54, one result | 4.7 | 6.9 |
| draw | drawing model, decoder, canvas (0.38 or 0.44), one result | 4.6 | 6.8 |
| decode | the same and the decoder's working memory 1.81 | **6.4** | **8.7** |
| *everything loaded* | *all of it at once* | *12.6* | *16.5* |

- Each further description in the run adds its result to every stage: with 32 of them 0.49 GB for klein (6.9 GB at most) and up
  to 0.16 GB for Z-Image (8.8 GB).
- Z-Image does not stay under 8 GB, but it does stay under what the GPU may use.
- The largest single buffer is klein's or Z-Image's table of words, 0.78 GB; at 2048 x 2048 it is a picture in the decoder, 2.15 GB.
- macOS also keeps the model files it read in memory it has to spare, and gives that up when a program needs it. It is not in
  the table.

The decoder's working memory grows with the picture. For klein, one description:

| pixels | draw | decode |
|---|---|---|
| 1360 x 768 | 4.6 | 6.4 |
| 1536 x 1024 | 4.7 | 7.5 |
| 2048 x 1536 | 5.2 | 10.7 |
| 2048 x 2048 | 5.6 | 12.8, more than a 16 GB Mac has for the GPU |

## Measured

On a Mac mini with an M4 and 16 GB, macOS 15.8, with the model on an external hard disk. The peak is what `/usr/bin/time -l` calls
the peak memory footprint; nothing was swapped.

| klein | peak | one picture | of that drawing |
|---|---|---|---|
| 512 x 512 | 6.36 GB | 14 s | 11 s |
| 1024 x 1024 | 6.48 GB | 43 and 45 s | 39 and 41 s |

Loading came on top, once per run: 68 s for the text model and 74 to 81 s for the drawing model from that disk.

## Work in pieces

On a slow GPU one drawing step can take ten seconds. macOS stops GPU work that runs for too long, and the screen stands still
meanwhile. So the text model, both drawing models and the decoder mark places where the work can be cut (`Gpu.hand_in`). At such a
place the work so far is sent off and waited for if it should take a quarter of a second or more, going by how fast this GPU
has been so far. Each wait costs about 0.3 to 0.5 ms on an M4.

The smallest piece is one kernel call. The largest of those at 1024 x 1024 are the decoder's two convolutions over 512 x 512
pixels with 512 channels and 1024 x 1024 with 256: about 6 x 10¹¹ products each, and four times that at 2048 x 2048.
