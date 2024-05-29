### Link (HOC)
`Link: (Component, link, screenParams) => (props: ComponentProps) => JSX.Element`

동작
- Link 고차 컴포넌트는 네비게이션 링크로 변환할 컴포넌트를 받아서, 클릭 시 지정된 스크린으로 네비게이션하는 기능을 추가합니다.

인수
- `Component: ComponentType<P>` - 네비게이션 링크로 변환할 컴포넌트 타입을 전달합니다.
- `link: L` - 네비게이션할 스크린의 이름을 전달합니다.
- `screenParams?: AllParamList[L]` - 네비게이션할 때 전달할 매개변수를 선택적으로 전달합니다.

반환값 `(props: ComponentProps) => JSX.Element`
- 네비게이션 기능이 추가된 컴포넌트를 반환하는 함수입니다.

예제 코드
```tsx
// 네비게이션할 스크린의 이름과 매개변수 타입을 지정합니다.
type HomeScreenProps = { message: string };

// 기본 컴포넌트를 정의합니다.
const HomeScreen: React.FC<HomeScreenProps> = ({ message }) => (
  <View>
    <Text>{message}</Text>
  </View>
);

// HomeScreen 컴포넌트를 네비게이션 링크로 변환합니다.
const HomeLink = Link(HomeScreen, 'Home', { message: 'Hello, World!' });

const App = () => (
  <View>
    {/* 네비게이션 링크로 변환된 컴포넌트를 사용합니다. */}
    <HomeLink />
  </View>
);
```

주의사항
- link로 전달하는 스크린 이름은 반드시 AllParamList 타입에 정의되어 있어야 합니다.
- screenParams로 전달하는 매개변수는 선택적이며, 해당 스크린의 네비게이션 매개변수 타입과 일치해야 합니다.
- useNavigation 훅을 통해 네비게이션 객체를 가져오며, navigate 메서드를 사용하여 지정된 스크린으로 네비게이션합니다.
- Pressable 컴포넌트로 감싸서 클릭 이벤트를 처리합니다.

***

### generateResponsiveStyle

`generateResponsiveStyle: (number, number) => (number) => number`

동작
- `generateResponsiveStyle` 함수는 주어진 디바이스 너비를 기반으로 상대적인 크기를 계산할 수 있는 함수를 반환합니다.
- 반환된 함수는 동일한 인자에 대해 계산된 값을 캐싱하여, 재호출 시 캐시된 값을 반환합니다. 이를 통해 연산 비용을 최소화할 수 있습니다.

인수
- `currentDeviceWidth: number` 현재 디바이스의 너비를 전달합니다.
- `referenceDeviceWidth: number` 비교 기준이 되는 디바이스의 너비를 전달합니다.
- `computeCore?: (styleSize: number, currentDeviceWidth: number, referenceDeviceWidth: number) => number` (선택적): 상대적인 크기를 계산하는 사용자 정의 함수를 제공할 수 있습니다. 제공하지 않을 경우 기본 계산 로직이 사용됩니다.

반환값 `(targetSize: number) => number`
- 실제 스타일링에 적용할 크기를 계산하여 반환하는 계산함수를 반환합니다.

예제 코드
```tsx
const currentDeviceWidth = Dimensions.get('window').width; // 현재 디바이스의 너비
const referenceDeviceWidth = 393; // 예: iPhone 15의 너비
const targetSize = 40; // 계산하고자 하는 타겟 사이즈

const relativeSizeConverter = generateResponsiveStyle(
  currentDeviceWidth,
  referenceDeviceWidth,
);

console.log(relativeSizeConverter(targetSize)); // 계산된 동적 사이즈 값 반환
```

예외
- `Invalid cache key: The requested key is not present in the cache.` 캐시에서 유효하지 않은 값에 접근하였을 때 발생합니다. 전달된 인수가 숫자인지 확인해주세요.

아티클
- [기기별 사이즈에 따른 레이아웃 너비 개선](https://medium.com/@jeongbaebang/%EC%9D%BC%EA%B4%80%EB%90%9C-%EB%94%94%EC%9E%90%EC%9D%B8-%EA%B2%BD%ED%97%98%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B0%9C%EB%B0%9C%EC%A0%81-%EA%B3%A0%EB%AF%BC-%EB%94%94%EC%9E%90%EC%9D%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C%EA%B3%BC-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EC%9D%98-%ED%99%9C%EC%9A%A9-d1a8b0bd126b)

***

### responsiveStyleAdapter

`responsiveStyleAdapter: ((number) => number, options?: StyleKeys[] = ['flex']) => (style) => style`

동작
- 전달된 스타일 객체 내의 각 스타일 속성 중 숫자값에 대해서 계산을 수행합니다. 숫자가 아닌 값은 변경 없이 그대로 반환됩니다.

인수
- `converter: (targetSize: number) => number` - 객체를 순회하면서 계산을 수행할 함수를 전달합니다.
- `options?: StyleKeys[]` - 계산에서 제외될 키 값을 명시합니다. 기본값은 ['flex']로, flex 키에 해당하는 값은 계산하지 않습니다.

반환값 `(style) => style`
- 입력된 스타일 객체를 계산하여 적용된 새로운 스타일 객체를 반환하는 함수입니다.

예제 코드
```tsx
const currentDeviceWidth = Dimensions.get('window').width; // 현재 디바이스의 너비
const referenceDeviceWidth = 393; // 예: iPhone 15의 너비
const converter = generateResponsiveStyle(
  currentDeviceWidth,
  referenceDeviceWidth,
);
const sizeConverter = responsiveStyleAdapter(converter);

const styles = StyleSheet.create({
  container: sizeConverter({
    backgroundColor: color.container.background,
    borderRadius: 8,
    paddingHorizontal: 16,
    paddingVertical: 8,
  }),
  text: {
    color: color.font,
  },
});
```

***

### Cache

`Cache: <K, V>() => Cache<K, V>`

동작
- 키와 값을 저장하고, 캐싱된 값을 관리하는 기능을 제공합니다. 캐싱된 값을 조회하거나, 새로운 값을 계산하여 저장할 수 있습니다.

인수
- 없음

반환값 
- cache 인스턴스를 반환합니다.

메서드
- `find(key: K): V`

  - **동작**: 주어진 키에 해당하는 값을 캐시에서 찾습니다. 캐시에 값이 없으면 `ReferenceError`를 발생시킵니다.
  - **인수**: `key: K` - 찾고자 하는 키.
  - **반환값**: `V` - 키에 해당하는 값.

- `set(key: K, value: V): void`

  - **동작**: 주어진 키와 값을 캐시에 저장합니다.
  - **인수**: `key: K` - 저장할 키, `value: V` - 저장할 값.

- `has(key: K): boolean`

  - **동작**: 주어진 키가 캐시에 있는지 여부를 확인합니다.
  - **인수**: `key: K` - 확인할 키.
  - **반환값**: `boolean` - 키가 캐시에 있으면 `true`, 없으면 `false`.

- `calculate(key: K, fn: (key: K) => V): V`

  - **동작**: 주어진 키가 캐시에 있으면 해당 값을 반환하고, 없으면 `fn` 함수를 사용하여 값을 계산하고 캐시에 저장한 후 반환합니다.
  - **인수**: `key: K` - 계산할 키, `fn: (key: K) => V` - 값을 계산할 함수.
  - **반환값**: `V` - 키에 해당하는 값.

예제 코드
```tsx
const cache = new Cache<number, string>();

cache.set(1, 'value1');

console.log(cache.find(1)); // 'value1'
console.log(cache.has(2)); // false

const calculateFunction = (key: number) => `calculatedValue${key}`;

console.log(cache.calculate(2, calculateFunction)); // 'calculatedValue2'
console.log(cache.find(2)); // 'calculatedValue2'
```

***