

```
// tests/demo.js
import { suite } from 'uvu'
import * as assert from 'uvu/assert'
const test = suite('test')

class MyFirstJUnitJupiterTests {
  abc: number = 1

  a() {
    console.dir(this)
    assert.is(Math.sqrt(4), 2)
  }

}

const obj = new MyFirstJUnitJupiterTests()

test('aa', obj.a.bind(obj))

test.run();
```