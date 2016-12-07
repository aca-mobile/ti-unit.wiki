## L

We don't spy on L directly (it's a macro), instead we provide a mock implementation which returns our key. Now we can create a simple expectation on the surrounding function!

```
L = function(s){
   return s;
};

function _onAuthLoginError() {
    Alloy.Globals.notifications.showError(L(‘my.message’));
}
 
it('should show error message when a login error has occured', function(){
    spyOn(Alloy.Globals.notifications, 'showError');
    controllerUnderTest.test._onAuthLoginError();
    expect(Alloy.Globals.notifications.showError).toHaveBeenCalledWith(‘my.message’);
});
```

## $, Alloy.Globals, Alloy.CFG

We need to manually create mock implementations of _$_, _Alloy.Globals_ and _Alloy.CFG_ and put them in the global scope. We are currently investigating if we can lessen the boilerplate by auto-generating these controllers in the following way, though this feature is still under development.
```
var $ = require('tiunit/mockcontroller').createControllerMock('./app/controllers/myController.js');
```

