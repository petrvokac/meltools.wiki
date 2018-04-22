# Melbash

## dogpl.sh

Run `gnuplot` with all [Gnuplot](www.gnuplot.info) scripts named `*.gpl` in the current directory.

## lmelcor1.sh

Assuming `melcor` is the MELCOR 1.8.6 executable name, this script finds all processes with this executable and lists their working directory.

## lmelcor2.sh

Dtto for MELCOR 2.x assuming executable name `melcor2`. 

## lmelcor.sh

Runs `lmelcor2.sh` and `lmelcor1.sh`.

## lmeltail.sh

Tail of the last 3 lines of `nohup.out` in all directories found by `lmelcor.sh`.

## lmelstp.sh

Run `touch MELSTP` in all directories found by `lmelcor.sh`.
