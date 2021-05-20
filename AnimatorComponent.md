# AnimatorComponent

## References

* Inheritance : [`SComponent`](SComponent)

## Member Functions
|Return|Function|Description|
|-:|:---|:---|
|void |Init () override|첫 생성 후 Tick() 단계 전 한번만 호출되는 함수
|void |Tick (float elapsedTime) override|매 프레임마다 호출되는 함수
|void |Exterminate () override|소멸 시 호출되는 함수
|void |SetMesh (DrawableSkinnedMeshComponent *mesh)|애니메이터에 바인딩 될 매쉬 데이터를 지정
|void |PlayAnimation (Animation *animation)|애니메이터에 바인딩 할 애니메이션을 지정


