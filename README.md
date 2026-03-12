# Data-structure-practical-program-29
def infix_to_postfix(exp):
    stack = []
    postfix = ""
    priority = {'+':1, '-':1, '*':2, '/':2}

    for ch in exp:
        if ch.isalnum():
            postfix += ch
        else:
            while stack and priority.get(ch,0) <= priority.get(stack[-1],0):
                postfix += stack.pop()
            stack.append(ch)

    while stack:
        postfix += stack.pop()

    return postfix

exp = "A+B*C"
print("Postfix:", infix_to_postfix(exp))
Postfix: ABC*+
