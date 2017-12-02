### ReadOnly View Block
***
HTML Code

    <div wicket:id="{logic}Block" class="form-group">
        <wicket:container wicket:id="{logic}VContainer">
            <label>
                <wicket:message key="{logic}View">{{logic}View}</wicket:message>
            </label>
            <div wicket:id="{logic}View" class="form-control"></div>
        </wicket:container>
    </div>
***
Java Code

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}VContainer;
    protected String {logic}Value;
    protected ReadOnlyView {logic}View;
	
    protected void init{Logic}Block() {
        this.{logic}Block = new WebMarkupBlock("{logic}Block", Size.Twelve);
        this.form.add(this.{logic}Block);
        this.{logic}VContainer = new WebMarkupContainer("{logic}VContainer");
        this.{logic}Block.add(this.{logic}VContainer);
        this.{logic}View = new ReadOnlyView("{logic}View", new PropertyModel<>(this, "{logic}Value"));
        this.{logic}VContainer.add(this.{logic}View);
    }