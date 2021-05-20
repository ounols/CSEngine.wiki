# SComponent

## References

* Inheritance : [`SObject`](SObject), [`VariableBinder`](VariableBinder)

## Member Functions
|Return|Function|Description|
|-:|:----|:----|
||SComponent (std::string classType)|생성자
||SComponent (const SComponent& src)|생성자
|virtual void |Start () override|컴포넌트 생성 후 Tick() 함수 호출 전 단계에서 한번만 호출
|virtual SComponent* |Clone (SGameObject* object)|이전 컴포넌트의 일반적인 복제를 진행하는 함수
|virtual void |CopyReference (<br/>SComponent* src, <br/>std::map<SGameObject*, SGameObject*> <br/>lists_obj, std::map<SComponent*, SComponent*> lists_comp)|이전 컴포넌트의 레퍼런스도 모두 복제를 진행하는 함수
|virtual auto |GetComponent () -> SObject* |해당 컴포넌트를 반환
|void |SetGameObject (SGameObject *object)|해당 컴포넌트를 바인딩 할 게임 오브젝트를 지정
|virtual [SGameObject*](SGameObject) |GetGameObject () const|해당 컴포넌트를 가지고 있는 게임 오브젝트를 반환
|virtual bool |GetIsEnable () const|활성화 여부 반환
|virtual void |SetIsEnable (bool is_enable)|활성화 여부 적용
|std::string |GetClassType () const|클래스 타입을 문자열 형태로 반환
|void |SetClassType (std::string type)|클래스 타입을 문자열 형태로 적용


