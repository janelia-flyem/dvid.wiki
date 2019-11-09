If kafka logging is configured (see config-full.toml example in /scripts/distro-files), a number of JSON messages are produced to kafka when mutations are made to a subset of datatypes.  This page documents the JSON messages using the Go types they represent.

## labelmap

### POST /merge
```
{
  "Action":     "merge",
  "Target":     uint64,
  "Labels":     []uint64,
  "UUID":       string(versionuuid),
  "MutationID": uint64,
  "Timestamp":  time.Now().String()
}

{
  "Action":     "merge-complete",
  "MutationID": uint64,
  "UUID":       string(versionuuid),
  "Timestamp":  time.Now().String()
}
```

### POST /cleave
```
{
  "Action":             "cleave",
  "OrigLabel":          uint64,
  "CleavedLabel":       uint64,
  "CleavedSupervoxels": []uint64,
  "MutationID":         uint64,,
  "UUID":               string(versionuuid),
  "Timestamp":          time.Now().String(),
}

{
  "Action":     "cleave-complete",
  "MutationID": uint64,
  "UUID":       string(versionuuid),
  "Timestamp":  time.Now().String(),
}
```

### POST /split
```
{
  "Action":     "split",
  "Target":     uint64,
  "NewLabel":   uint64,
  "Split":      string,
  "MutationID": uint64,
  "UUID":       string(versionuuid),
  "SVSplits":   map[uint64]SVSplit,
  "Timestamp":  time.Now().String()
}

SVSplit above is the following:
{
  "Split": uint64,
  "Remain": uint64
}

{
  "Action":     "split-complete",
  "MutationID": uint64,
  "UUID":       string(versionuuid),
  "Timestamp":  time.Now().String(),
}
```

### POST /maxlabel
```
{				
  "Action":    "post-maxlabel",
  "MaxLabel":  uint64,
  "UUID":      string(versionuuid),
  "Timestamp": time.Now().String()
}
```

## POST /nextlabel
```
{
  "Action":      "post-nextlabel",
  "Start Label": uint64,
  "End Label":   uint64,
  "UUID":        string(versionuuid),
  "Timestamp":   time.Now().String(),
}
```


## labelarray

## keyvalue

## annotation
