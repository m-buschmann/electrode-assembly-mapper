# Writing Component JSON and Assembly Files

Component JSON files describe individual hardware components and their internal
pin mappings. Assembly CSV files describe how instances of those components are
physically connected.
In general, exact pad names are arbitrary, as long as they are used consistently between all related JSON and assembly files.

## TLDR

- Put each component model in a `.json` file under `modular_mapping_files/`.
- Give the model a `name`, a `component_type`, and an input-to-output `mapping`.
- Name assembly instances by category and selection order, such as `electrode_0`
  or `rigid_pcb_0`.
- Use mapping values as CSV source pins and mapping keys as CSV destination pins.
- Assembly CSV headers must contain `source_instance`, `source_pin`,
  `destination_instance`, and `destination_pin`; commas and semicolons are
  supported.

## Component JSON

Save component models under `modular_mapping_files/` as `.json` files.

```json
{
  "name": "32-lin-C-620-3200",
  "component_type": "electrode",
  "mapping": {
    "1": "R16",
    "2": "L16"
  }
}
```

- `name`: Unique reusable model name. Reusing the same model creates another instance; registering the same name twice is rejected.
- `component_type`: Usually `electrode`, `flex_pcb`, `rigid_pcb`, or `headstage`. Unknown values are accepted.
- `mapping`: Required. It maps input pin names to output pin names.
- Optional fields such as `comment`, `orientation`, and `headstage` may be included.

For `"input": "output"`, the router creates `in_input -> out_output`.

Rules:

- Digit-only pin names are normalized to integers.
- Pin names must exactly match assembly CSV pin names.
- Multiple input pins cannot map to the same output pin.
- Missing `name` uses the JSON filename without `.json`.
- Missing `component_type` uses `"component"`.
- Missing `mapping` is rejected.
- Empty pin names and periods in pin names are not validated; do not use them.

### Electrode JSON

ALways use numeric mapping keys for DXF electrode contacts:

```json
"1": "R16"
```

- Sort contacts numerically from highest Y to lowest Y.
- Number the first (highest-Y) contour `1`.
- The lowest-Y contour is translated to `(0, 0)`.
- The mapping value is the physical solder pad reached at that contact.

Example: [32-lin-C-620-3200.json](modular_mapping_files/electrodes/32-lin-C-620-3200.json)

### Flex PCB JSON

Flex PCB mappings connect flex-side input pads to output pads.

```json
"L1": "R1"
```

`L1` is the flex-side input and `R1` is the flex-side output.

### Rigid PCB JSON

Rigid PCB mappings connect PCB input pads to connector or output pins.

```json
"P$32": "28"
```

- `P$32` is the PCB input pin.
- `28` is the PCB output/channel pin.
- Include a `comment` when PCB numbering needs clarification.

Example: [pcb_32ch_002.json](modular_mapping_files/pcbs/pcb_32ch_002.json)

### Headstage JSON

Headstage mappings connect headstage input pins to channel numbers.

```json
"in0": "0"
```

The key must match the destination pin used in the assembly CSV. Preserve any product-specific names or 0-indexing.

Examples:

- [headstage_ZD32.json](modular_mapping_files/headstages/headstage_ZD32.json)
- [headstage_Intan32.json](modular_mapping_files/headstages/headstage_Intan32.json)

## Assembly CSV

Assembly CSV files describe directed connections between component instances.
They may use comma or semicolon delimiters.

The loader requires these column names to be present:

```csv
source_instance,source_pin,destination_instance,destination_pin
electrode_0,R16,rigid_pcb_0,P$32
rigid_pcb_0,28,headstage_0,in7
```

Each row means:

```text
source_instance.out_source_pin -> destination_instance.in_destination_pin
```

Do not add `out_` or `in_` manually.

### Instance names

Names are assigned from component category and upload order:

```text
electrode_0
flex_pcb_0
rigid_pcb_0
headstage_0
```

Instance numbers restart independently for each category. Names should not be empty or contain periods.

## Pin Direction

For a JSON mapping:

```json
"P$32": "28"
```

- Use `28` as `source_pin` when routing outward from the PCB.
- Use `P$32` as `destination_pin` when routing into the PCB.

For an electrode mapping:

```json
"1": "R16"
```

use `R16` as `source_pin` in the assembly CSV.

For a headstage mapping:

```json
"in0": "0"
```

use `in0` as `destination_pin`.

## Validation

The loader rejects:

- Missing CSV headers.
- Unknown or malformed instance names.
- Source pins used more than once.
- Destination pins used more than once.
- Unrecognized delimiters.
- Duplicate model names.
- Duplicate JSON output pins.

Each source and destination pin must have one-to-one connectivity; do not create branches.



## Common Pin Naming

- Electrode contours are numbered from highest Y to lowest Y, starting at 1.
- When an electrode or PCB has left and right rows of pads, use `L1` through
  `L<n>` and `R1` through `R<n>`, for example `L1-L32` and `R1-R32`.
- Number PCB pads starting at the top-right corner and proceed counterclockwise.
  View the back side as if the PCB were flipped, with the back side facing up,
  before applying the numbering.
- When a PCB has separate front and back solder pads, prefix front-side names
  with `T` and back-side names with `B`, for example `T1-T32` and `B1-B32`.
- Name headstage input and output pins according to the corresponding product
  or datasheet pinout. Preserve the exact pin names used in the selected
  headstage JSON mapping and assembly CSV. If applicable, use 0-indexing.