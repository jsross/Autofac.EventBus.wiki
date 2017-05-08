Welcome to the workflow-prototype wiki!

This is a very rough prototype of a workflow framework. The basic premise is to decouple related workflows of a larger business workflow process by using autofac interception to create an event publishing/listening framework. The framework should be as non invasive as possible and easy to read/use.

See http://docs.autofac.org/en/latest/advanced/interceptors.html#enable-interception-on-types

### Publishing Events

Inject the IEventHub into the publishing class and call Enqueue

    [Intercept(typeof(EventPublisherInterceptor))]
    public class Manager : IManager
    {
        private IEventHub _eventManager;

        public Manager(IEventHub eventManager)
        {
            _eventManager = eventManager;
        }

        public void DoSomething()
        {
            //Do some stuff

            _eventManager.Enqueue("SomeEvent", new { multiStepTask = multiStepTask });
        }
    }


