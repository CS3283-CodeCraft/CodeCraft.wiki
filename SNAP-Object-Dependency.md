### morphic.js
#### Contains:
##### Color
##### Point
##### Rectangle
##### Node
##### Morph
##### WorldMorph
##### HandMorph
##### ShadowMorph
##### FrameMorph
##### MenuMorph
##### MenuItemMorph
##### HandleMorph
##### StringFieldMorph
##### ColorPickerMorph
##### SliderMorph
##### `MouseSensorMorph
##### ListMorph
##### TriggerMorph
##### ScrollFrameMorph
##### InspectorMorph
##### StringMorph
##### TextMorph
##### PenMorph
##### ColorPaletteMorph
##### ColorPickerMorph
##### BlinkerMorph
##### CursorMorph
##### BoxMorph
##### SpeechBubbleMorph
##### CircleBoxMorph
##### SliderButtonMorph
##### BouncerMorph

### objects.js
#### Contains:
##### SpriteMorph
Require: PenMorph, Color, VariableFrame, ScriptsMorph, List, Point, Morph, CommandBlockMorph, RingMorph, ReporterBlockMorph, HatBlockMorph, ToggleMorph, MenuMorph, TextMorph, PushButtonMorph, VariableDialogMorph, BlockDialogMorph, ScrollFrameMorph, InputFieldMorph, Sound, SpriteBubbleMorph, WatcherMorph, SpriteHighlightMorph, Custome
##### StageMorph
Require: FrameMorph, Point, ThreadManager, VariableFrame, List, Color, ToggleMorph, TextMorph, PushButtonMorph, VariableDialogMorph, MenuMorph, BlockDialogMorph, BlockEditorMorph, Costume
##### SpriteBubbleMorph
Require: SpeechBubbleMorph, TextMorph, Morph, ListWatcherMorph, Point,
##### Costume
Require: Rectangle, Costume, PaintEditorMorph, CostumeEditorMorph, DialogBoxMorph
##### SVG_Costume
Require: Costume, Image
##### CostumeEditorMorph
Require: Morph, Costume, Point, Color
##### Sound
Require: 
##### Note
Require: Error, 
##### CellMorph
Require: BoxMorph, Color, TextMorph, Morph, ListWatcherMorph
##### WatcherMorph:
Require: BoxMorph, Color, StringMorph, Point, CellMorph, SliderMorph, MenuMorph, FileReader, DialogBoxMorph
##### StagePrompterMorph:
Require: BoxMorph, StringMorph, InputFieldMorph, PushButtonMorph, Color, Point
##### SpriteHighlightMorph: 
Require: Morph

### thread.js
##### ThreadManager
require: Process, ListWatcherMorph
##### Process
require: Context, List, Error, WatcherMorph, Point, StagePrompterMorph, XMLHttpRequest, XML_Element, Date, Error, Note, 
##### Context
require: VariableFrame, RingMorph, 
##### Variable
require: Variable, 
##### VariableFrame
require: Error, Variable

### widgets.js
##### PushButtonMorph
require: TriggerMorph, Color, Point, StringMorph, 
##### ToggleButtonMorph
require: PushButtonMorph, Point, StringMorph, 
##### TabMorph
require: ToggleButtonMorph, Point, 
##### ToggleMorph
require: PushButtonMorph, Color, Point, TextMorph, StringMorph, ToggleElementMorph, Morph, 
##### ToggleElementMorph
require: TriggerMorph, Point, Color, StringMorph, 
##### DialogBoxMorph
require: Morph, Color, Point, TextMorph, InputFieldMorph, AlignmentMorph, SliderMorph, ScrollFrameMorph, PushButtonMorph, Date, ToggleMorph, SpeechBubbleMorph, StringMorph, Morph, 
##### AlignmentMorph
require: Morph, Point, 
##### InputFieldMorph
require: Morph, StringFieldMorph, ArrowMorph, Color, MenuMorph, 

### blocks.js
##### SyntaxElementMorph
require: Morph, Point, Color, InputSlotMorph, ArgLabelMorph, MultiArgMorph,RingMorph, ReporterBlockMorph, TextSlotMorph, ArgMorph, BooleanSlotMorph, CommandSlotMorph, RingCommandSlotMorph, RingReporterSlotMorph, CSlotMorph, ColorSlotMorph, TemplateSlotMorph, FunctionSlotMorph, ReporterSlotMorph, SymbolMorph, StringMorph, TextMorph, SpeechBubbleMorph, 
##### BlockMorph
require: SyntaxElementMorph, MenuMorph, Color, DialogBoxMorph, Point, Image, RegExp, PrototypeHatBlockMorph, HatBlockMorph, TemplateSlotMorph, BlockHighlightMorph, 
##### CommandBlockMorph
require: BlockMorph, Point, 
##### ReporterBlockMorph
require: BlockMorph, Point, DialogBoxMorph, 
##### ScriptsMorph
require: FrameMorph, BoxMorph, Color, Point, MenuMorph, BlockDialogMorph, BlockEditorMorph, CommentMorph, 
##### ArgMorph
require: SyntaxElementMorph, Color, Point, CellMorph, 
##### CommandSlotMorph
require: ArgMorph, Color, Point, MenuMorph, 
##### CSlotMorph
require: CommandSlotMorph, Color, Point, RegExp, 
##### InputSlotMorph
require: ArgMorph, StringMorph, ArrowMorph, Color, Point, MenuMorph, DialogBoxMorph, DialogBoxMorph,
##### BooleanSlotMorph
require: ArgMorph, Point, 
##### ArrowMorph
require: Morph, Color, Point, 
##### ColorSlotMorph
require: ArgMorph, Color, Point, ColorPaletteMorph, 
##### HatBlockMorph
require: CommandBlockMorph, Point, 
##### BlockHighlightMorph
require: Morph
##### MultiArgMorph
require: ArgMorph, FrameMorph, Point, MenuMorph, DialogBoxMorph, 
##### TemplateSlotMorph
require: ArgMorph, ReporterBlockMorph, Color
##### FunctionSlotMorph
require: ArgMorph, Point, Color, 
##### ReporterSlotMorph
require: FunctionSlotMorph, ArgMorph, 
##### RingMorph
require: ReporterBlockMorph, Point, 
##### RingCommandSlotMorph
require: CommandSlotMorph, Color, 
##### RingReporterSlotMorph
require: ReporterSlotMorph, 
##### SymbolMorph
require: Morph, Point, Color, 
##### CommentMorph
require: BoxMorph, Color, ArrowMorph, TextMorph, HandleMorph, Point, FrameMorph, StringMorph, MenuMorph, Morph, 
##### ArgLabelMorph
require: ArgMorph, Point, 
##### TextSlotMorph
require: InputSlotMorph, TextMorph, ArrowMorph, Color, 


(to be finished)