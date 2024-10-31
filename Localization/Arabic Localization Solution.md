# Arabic的本地化流程

## 重要的概念

* 1、RTL的场景里面，UIView的Bounds并不会反转，左上角仍然是(0, 0)。
* 2、一些需要使用setFrame:的场景，要自己处理好反转逻辑。

|UIKit                      |Auto Flip        |
|---------------------------|-----------------|
|UIProgressView             |Yes              |
|UISlider                   |Yes              |
|UICollectionView           |Yes/No           |
|UITextField                |Yes/No           |
|UITextView                 |Yes/No           |

## 工作流

* 1、添加Arabic的语言支持。
  
  只有在工程添加了Arabic的语言，表明本App需要支持阿拉伯地区。在系统设置了Arabic语言，App的View才会自动进行阿拉伯本地化镜像处理。

* 2、图片镜像反转。
  
  像返回按钮，左/右箭头等有方向性的，要根据特定场景进行反转。
  ```Objective-C
  UIImage *image = [UIImage imageNamed:@"chevron.backward"];
  if ([UIView userInterfaceLayoutDirectionForSemanticContentAttribute:UIView.appearance.semanticContentAttribute] == UIUserInterfaceLayoutDirectionRightToLeft) {
    image = [image imageFlippedForRightToLeftLayoutDirection];
  }
  ```

* 3、UIEdgeInsets修改支持镜像反转。
  
  UIEdgeInsets.left和UIEdgeInsets.right不会自动进行镜像反转。
  
  Masonry的make.edges需要做反转。
  ```Objective-C
  // 原来的edges实现
  - (MASConstraint *)edges {
    return [self addConstraintWithAttributes:MASAttributeTop | MASAttributeLeft | MASAttributeRight | MASAttributeBottom];
  }

  // 扩展后的实现
  - (MASConstraint *)directionalEdges {
    return [self addConstraintWithAttributes:MASAttributeTop | MASAttributeLeading | MASAttributeTrailing | MASAttributeBottom];
  }
  ```

* 4、约束不要再使用left和right，除了特定有方向性的场景（如：摇控，地图东西方等）。
  
  上面的UIEdgeInsets的left和right反转就是leading和trailing使用的一种情况。
  ```Objective-C
  // 从前，一旦支持阿拉伯，这里的left还是左边10个偏移，右边无偏移。
  UIView *view;
  [view mas_makeConstraints:^(MASConstraintMaker *make) {
        make.left.equalTo(view.superview).offset(10.0f);
        make.right.equalTo(view.superview).offset(0.0f);
  }];
  // 阿拉伯国际化，这时候会自动镜像阿拉伯右边10个偏移，左边无偏移。
  UIView *view;
  [view mas_makeConstraints:^(MASConstraintMaker *make) {
        make.leading.equalTo(view.superview).offset(10.0f);
        make.trailing.equalTo(view.superview).offset(0.0f);
  }];
  ```

* 5、UITextField和UITextView镜像输入，内容大多数右对齐。（输入浏览器地址栏等除外）
  
  可以为UITextField和UITextView增加以下方法来设置反转对齐。
  ```Objective-C
  - (void)setFlipsTextAlignment:(BOOL)flipsTextAlignment {
      objc_setAssociatedObject(self, @selector(flipsTextAlignment), @(flipsTextAlignment), OBJC_ASSOCIATION_RETAIN_NONATOMIC);
      if ([UIView userInterfaceLayoutDirectionForSemanticContentAttribute:UIView.appearance.semanticContentAttribute] == UIUserInterfaceLayoutDirectionRightToLeft) {
          self.textAlignment = NSTextAlignmentRight;
      } else {
          self.textAlignment = NSTextAlignmentLeft;
      }
  }
  ```
* 6、自定义UICollectionViewFlowLayout，需要自行处理镜像反转。
  
  需要反转的情况：整个UICollectionViewFlowLayout都重写了，自行处理了每个Cell的UICollectionViewLayoutAttributes.frame。需要实现以下方法，来表示要反转。（可能是哪里用得不对吧？目前用以下处理即可）
  ```Objective-C
  - (BOOL)flipsHorizontallyInOppositeLayoutDirection {
      return [UIView userInterfaceLayoutDirectionForSemanticContentAttribute:UIView.appearance.semanticContentAttribute] == UIUserInterfaceLayoutDirectionRightToLeft;
  }
  ```
  不需要反转的情况：除了以上处理，还要实现以下方法。
  ```Objective-C
  - (UIUserInterfaceLayoutDirection)developmentLayoutDirection {
      return self.flipsHorizontallyInOppositeLayoutDirection ? UIUserInterfaceLayoutDirectionRightToLeft : UIUserInterfaceLayoutDirectionLeftToRight;
  }
  ```

* 