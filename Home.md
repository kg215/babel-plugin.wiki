如何写一个babel插件
Babel 的三个主要处理步骤分别是： 解析（parse），转换（transform），生成（generate）。

第一步,先用babel解析代码
`const babel = require('@babel/core');
const c= `let test=n*n`;

let ast = babel.parse(c);
console.log(ast);`

第二步,转换:
转换有两步:
1.遍历
`babel.traverse(ast,{
        Identifier(path){
            console.log(path);
        }
    }
);`
VariableDeclaration是所有的变量声明类型的遍历(type:VariableDeclaration),想要类型的尽管去ast explorer去查询
2.构建
`const babel = require('@babel/core');
const t = require('@babel/types');
const c= `var test=n*n`;

let ast = babel.parse(c);
babel.traverse(ast,{
        Identifier(path){
            if(t.isIdentifier(path.node,{name:"test"})){
                // console.log(path.node);
            }
        },
        BinaryExpression(path){
            if(t.isBinaryExpression(path.node,{operator:"*"})){
                let newNode = t.binaryExpression("+",path.node.left,path.node.right);
                path.replaceWith(
                    newNode
                );
            }
        }
    }
);`

最后生成
`const generate=require("babel-generator").default;

...以上

const {code} = generate(ast);
console.log(code);`

全部代码
`const babel = require('@babel/core');
const t = require('@babel/types');
const generate = require("@babel/generator").default;
const c = `var test=n*n`;


let ast = babel.parse(c);
babel.traverse(ast,{
        Identifier(path){
            if(t.isIdentifier(path.node,{name:"test"})){
                // console.log(path.node);
            }
        },
        BinaryExpression(path){
            //先验证是不是isBinaryExpression类型,处了is开头的验证方法,还有assert断言方法,t.assertBinaryExpression,直接抛出异常
            if(t.isBinaryExpression(path.node,{operator:"*"})){
                //然后构建新的BinaryExpression类型的ast
                let newNode = t.binaryExpression("+",path.node.left,path.node.right);
                //转换完成
                path.replaceWith(
                    newNode
                );
            }
        }
    }
);


const {code} = generate(ast);
console.log(code);`
