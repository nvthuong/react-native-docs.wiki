# Passing component to prop

## component

const Cart = (props) => {
  return (
        <View style={styles.container}>
            {props.children}
        </View>
    );
}

## using component
import Cart from '<PathFile>';
<Card>
  <Text>{data}</Text>
</Card>

