```

//
//  SyntaxHighlightTextStorage.m
//  TextKitNotepad
//
//  Created by tangyuhua on 2017/4/28.
//  Copyright © 2017年 Colin Eberhardt. All rights reserved.
//

#import "SyntaxHighlightTextStorage.h"

@implementation SyntaxHighlightTextStorage
{
    NSMutableAttributedString *_backingStore;
}

- (id)init
{
    if (self = [super init]) {
        _backingStore = [NSMutableAttributedString new];
    }
    return self;
}


// 获取内容
- (NSString *)string
{
    return [_backingStore string];
}

// 获取格式  (Doubt:为什么NSRange要设置成指针？)
- (NSDictionary *)attributesAtIndex:(NSUInteger)location
                     effectiveRange:(NSRangePointer)range
{
    return [_backingStore attributesAtIndex:location
                             effectiveRange:range];
}



// 设置内容
- (void)replaceCharactersInRange:(NSRange)range withString:(NSString *)str
{
    NSLog(@"replaceCharactersInRange:%@ withString:%@", NSStringFromRange(range), str);
    [self beginEditing]; // 这样才能通知相关的NSLayoutManager
    [_backingStore replaceCharactersInRange:range withString:str];
    [self  edited:NSTextStorageEditedCharacters | NSTextStorageEditedAttributes
            range:range
   changeInLength:str.length - range.length];
    [self endEditing];
}

// 设置样式
- (void)setAttributes:(NSDictionary<NSString *,id> *)attrs range:(NSRange)range
{
    NSLog(@"setAttributes:%@ range:%@", attrs, NSStringFromRange(range));
    
    [self beginEditing];
    [_backingStore setAttributes:attrs range:range];
    [self edited:NSTextStorageEditedAttributes range:range changeInLength:0]; // 会触发processEditing
    [self endEditing];
}

//processEditing


/*
 
 Cleans up changes made to the receiver and notifies its delegate and layout managers of changes.
 
  清理调用者做的改动，通知它(应该值的是textstorage 本身)的代理和layoutmanager
 你不需要直接调用这个方法， 方法一般是为了响应eidt in range 的改动
 
 这个方法是这么开始的：
 - 发通知：NSTextStorageWillProcessEditingNotification
 - fix 属性
 - 发通知： NSTextStorageDidProcessEditingNotification 
 - 然后 调用 textStorage:edited:range:changeInLength:invalidatedRange:  通知调用者关联的 layout managers
    processEditing sends notifications for when the text changes to the layout manager. It also serves as a convenient home for any post-editing logic.
 执行编辑的后续逻辑
 */
-(void)processEditing
{
    [self performReplacementsForRange:[self editedRange]];
    [super processEditing];
}

/*
 
 这一部分逻辑 changedRange 能表示被处理的那部分字符
 
 */

- (void)performReplacementsForRange:(NSRange)changedRange  //光标所在点的range，
{
    NSRange extendedRange = NSUnionRange(changedRange, [[_backingStore string]
                                                        lineRangeForRange:NSMakeRange(changedRange.location, 0)]);
    // 求两个区间的并集
    extendedRange = NSUnionRange(changedRange, [[_backingStore string]
                                                lineRangeForRange:NSMakeRange(NSMaxRange(changedRange), 0)]);
    [self applyStylesToRange:extendedRange];
}


- (void)applyStylesToRange:(NSRange)searchRange // location 为被编辑的这行的开头到编辑点在这一行中的位置
{
    // 1. create some fonts
    UIFontDescriptor* fontDescriptor = [UIFontDescriptor
                                        preferredFontDescriptorWithTextStyle:UIFontTextStyleBody];
    UIFontDescriptor* boldFontDescriptor = [fontDescriptor
                                            fontDescriptorWithSymbolicTraits:UIFontDescriptorTraitBold];
    UIFont* boldFont =  [UIFont fontWithDescriptor:boldFontDescriptor size: 0.0];
    UIFont* normalFont =  [UIFont preferredFontForTextStyle:UIFontTextStyleBody];
    
    // 2. match items surrounded by asterisks
    NSString* regexStr = @"(\\*\\w+(\\s\\w+)*\\*)\\s";
    NSRegularExpression* regex = [NSRegularExpression
                                  regularExpressionWithPattern:regexStr
                                  options:0
                                  error:nil];
    
    NSDictionary* boldAttributes = @{ NSFontAttributeName : boldFont };
    NSDictionary* normalAttributes = @{ NSFontAttributeName : normalFont };
    
    // 3. iterate over each match, making the text bold
    [regex enumerateMatchesInString:[_backingStore string]
                            options:0
                              range:searchRange
                         usingBlock:^(NSTextCheckingResult *match,
                                      NSMatchingFlags flags,
                                      BOOL *stop){
                             
                             NSRange matchRange = [match rangeAtIndex:1];
                             [self addAttributes:boldAttributes range:matchRange];
                             
                             // 4. reset the style to the original
                             if (NSMaxRange(matchRange)+1 < self.length) {
                                 [self addAttributes:normalAttributes
                                               range:NSMakeRange(NSMaxRange(matchRange)+1, 1)];
                             }
                         }];
}





//

@end

```