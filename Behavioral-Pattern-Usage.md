<h3>Chain of Responsibility</h3>

```python
from pypatterns.behavioral.chain import Chain, ChainLink


class ConcreteChainLinkThree(ChainLink):

    def handle(self, request):
        if request == 'handle_three':
            return "Handled in chain link three"
        else:
            return self.successor_handle(request)


class ConcreteChainLinkTwo(ChainLink):

    def __init__(self):
        super().__init__()
        self.set_successor(ConcreteChainLinkThree())

    def handle(self, request):
        if request == 'handle_two':
            return "Handled in chain link two"
        else:
            return self.successor_handle(request)


class ConcreteChainLinkOne(ChainLink):

    def __init__(self):
        super().__init__()
        self.set_successor(ConcreteChainLinkTwo())

    def handle(self, request):
        if request == 'handle_one':
            return "Handled in chain link one"
        else:
            return self.successor_handle(request)


class ConcreteChain(Chain):

    def __init__(self):
        super().__init__(ConcreteChainLinkOne())

    def fail(self):
        return 'Fail'


chain = ConcreteChain()

assert "Handled in chain link one" == chain.handle("handle_one")
assert "Handled in chain link two" == chain.handle("handle_two")
assert "Handled in chain link three" == chain.handle("handle_three")
assert "Fail" == chain.handle('handle_four')
```