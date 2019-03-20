```typescript
interface SearchPriceProps {
  onPriceChange: (event: React.ChangeEvent<HTMLInputElement>) => void
  price: number
}
const SearchPrice = (Props: SearchPriceProps) => {
  return (
    <div>
      Price:
      <input type="text" value={Props.price} onChange={Props.onPriceChange} />
    </div>
  )
}
```

```typescript
// react hook
const [price, setPrice] = useState(999)
```

And in the code

```typescript
<SearchPrice
	price={price}
    onPriceChange={e => {
    	setPrice(parseInt(e.target.value))
    }}
/>
```

#ref https://www.pluralsight.com/guides/typescript-pass-function-react