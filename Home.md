Welcome to the intellij-reference-diagram wiki!

# Notes for Plugin Dev
## Get PsiElement from Project with FQN
given FQN = "com.example.package.ClassName#methodName(parameter)"

Get PsiClass:
```
JavaPsiFacade.getInstance(project).findClass("com.example.package.ClassName", GlobalSearchScope.projectScope(project))
```
Get PsiMethods by name and resolve their types:
```
aClass.findMethodsByName("method1", true)[1].getParameterList().getParameters()[0].getType()
```

## Create FQN
```
psiClass.getName()
((PsiJavaFileImpl) psiClass.getContainingFile()).getPackageName()


psiMethod.getName()
psiMethod.getParameterList().getParameters()[0].getType().getPresentableText()
psiMethod.getContainingClass()
```

## Update Graph from Action
```
@Override
public void perform(AnActionEvent e) {
    // ...
    getBuilder(e).getPresentationModel().update();
}
```