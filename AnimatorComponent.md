# AnimatorComponent

## References

* Inheritance : [`SComponent`](cpp-api/scomponent)

## Member Functions
|Return|Function|Description|
|-:|:-|:-|
|void |Init () override|
|void |Tick (float elapsedTime) override|
|void |Exterminate () override|
|SComponent* |Clone (SGameObject *object) override|
|void |CopyReference (SComponent *src, std::map<..> lists_obj, std::map<..> lists_comp) override|
|void |SetValue (std::string name_str, Arguments value) override|
|std::string |PrintValue () const override|
|void |SetMesh (DrawableSkinnedMeshComponent *mesh)|
|void |PlayAnimation (Animation *animation)|


