HLVR Entity. An entity to make the player "speak" in HLVR. It's currently broken. 


```@PointClass base(Targetname, Parentname) = point_player_speak : "Used to force the HLVR player to speak"
[
	input SpeakConcept(string) : "Speak the desired concept. Optional string can be used to specify temp contexts for this speak (context1:value1)"
	input AddContext(string) : "Adds context (context1:value1,context2:value2)."
	input RemoveContext(string) : "Remove context (contextname)."
	input ClearContext(void) : "Clear all context."
	input SilencePlayer(bool): "Silence the player"
]

```