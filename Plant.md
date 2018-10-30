# Intent

The intent of the `Plant` type is to define a single item that is meant to be grown. This is meant for vegetable, fruit or tree crops, but could mean flowers also if necessary.

The goal of this type is to track the basic things that we care about with a plant.

Below are the initial priority fields of concern:

- Name -- What is the plant called, generally be as specific as possible.
- Seasonal Type -- Is this plant perennial or annual
- Zone -- What is the hardiness Zones for this plant
- Days to Germination -- How long after planting is the build up time
- Days to Harvest -- How long after germination does it typically bear 'fruit' to harvest.
- Notes -- Anything that should be kept track of

# Approach

The goal of this type is to essentially exist to act as a database item. The `Plant` should be a means to create a log of the things of concern with a plant so that the farmer does not have to keep track of that information on his/her own.

The eventual use of this is to then say that a `Plant` has been planted and then **Green Thumb** can alert the farmer to specific events.

# Limitations