
User can…

# Simple examples

**The Jack**: Upload a wav file and view a stroll-outlier “playable” score graph of the file, using a model that was learned from the file itself. (“Playable graph” means that we can play the sound, with a time-synched cursor moving horizontally on the graph with the sound.) 

(Slight Generalization: Create audio data collection, build and save models, run models on audio data, view results on “playable” graph). 


# Acquiring data

## Live streams

**Slabs**: Make a live data read, specifying what live data sources to tap into as well as how to process these (visualize, store, etc.). 

(Note: A general slabs interface can use much of the same “pipeline maker” GUI components.)


## Stored data

**WfTrans**: Create “waveform readers” that allow them to make audio collections and read this audio from various sources and formats.

**WfStore**: Explore audio collection. This includes viewing meta data (names, tags, duration, time intervals, etc.) as well as reading data items (e.g. visual representation of audio, hear audio, etc.)

(Generalization: create and explore data collections.)


# Annotations

**LiveAnnotator**: Create and edit tag collections and use these to “annotate time”, live. Example; Chose a tag collection and see buttons for each tag. When button is clicked, it flashes, indicating that an annotation interval has opened. If it’s clicked again, the annotation interval is closed and the button stops flashing. These (interval, tag) pairs (or (bt, tt, tag) triples) are saved in some way.

(Note: Some contexts might need mutually exclusive tags, some may allow overlapping. Some contexts might need to accommodate “punctual” annotations (no an interval, but simply some “marker” of a specific (single) timestamp.)

**TagTriggeredRecording**: Similar to LiveAnnotator but buttons trigger audio (or other live streams) recording. Overlapping annotation can easily be supported. Punctual annotations would probably use a buffer to record audio in an interval surrounding the marker time. 

**StoredDataAnnotator**: Find stored time-indexed data, and "view" (includes playing) the multi-dimensional data in such a way that intervals (including whole "files" or "sessions") can be annotated.


# Making and running complex processes

**ProcessParametrizer**: User can chose from a set of “processes” (pipelines, DAGs), view it’s structure, and set both functional nodes and input nodes to make a ready-to-use (or half-baked) runnable process.

**IntelligentCells**: User can chose & parametrize components, drop them in a “box”, and get a fully structured process. 

**DagMaker**: User can chose & parametrize components, and connect them to make what ever structured process they want. 

**ExplicitCache**: User can run processes on saved data, and results are saved. Example: Model training and model testing.

**AutoCache**: User can specify inner-nodes of a process that should cache their results and these stored intermediate results can automatically be used to not recalculate. Example: Train-test cycles.

