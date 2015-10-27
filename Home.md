Welcome to the intellij-reference-diagram wiki!

# Notes for Plugin Dev
## Get PsiElement from Project with FQN
given FQN = "com.example.package#methodName(parameter)"

Get PsiClass:
```
JavaPsiFacade.getInstance(project).findClass("com.example.package", GlobalSearchScope.allScope(project))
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