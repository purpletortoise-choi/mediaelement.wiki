## Generics
### Intro  
- Generics는 Components 단위로 개발하는 방법에서 유연하고 재사용성을 늘리는 기법으로 많이 사용되고 있다. 

### Hellow World of Generics
- ```echo```와 같은 명령어를 만들고자 해보자 
- ```echo```는 ```number | string```이 return 될수가 있다. 
- ```echo```의 return type은 ```any```로 선언함으로서 구현 가능하다.
```javascript
function identity(arg: any): any {
    return arg;
}
```
- ```any```도 모든 타입을 받을수 있는 generic에 속한다. 
- 하지만 ```any```를 return을 하게되면 type에 대한 정보를 잃게 된다.
- ```number```를 넣게 되도 ```any```로, ```string```을 넣어도 ```any```로 return

- 
