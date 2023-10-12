`@{`…`@}` has two different uses:

  * copying the same documentation among (ungrouped) members;
  * arranging members into groups.

The syntax has a subtle difference between these two uses, which can lead to bugs in the documentation:

  * For copying documentation among members, the `@{` must be _before_ the description.
  * For arranging members into groups, the `@{` must be _after_ the description.

```cpp
//! @{
//! Same documentation for both members.
void func1InGroup1();
void func2InGroup1();
//! @}
 
//! \name Group2
//! Description of group 2.
//! @{
void func1InGroup2();
void func2InGroup2();
//! @}
```

![image](https://github.com/swift-project/pilotclient/assets/3759289/14e6b95c-290d-460b-ba55-90d60091432a)